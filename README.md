# WCCS Emscripten Standalone

A standalone WebAssembly build based on **WCCS 1.0.3**, delivering a zero-import, JavaScript-glue-free `wccs.wasm`.

- **Upstream project**: https://github.com/Yuanyuan5510/WCCS
- **Upstream version**: `1.0.3` (C ABI 1)
- **Upstream license**: Apache-2.0, see LICENSE
- **Repository scope**: keeps only the WCCS C core, the public ABI, and the standalone WASM build; no native SDK, language bindings, or package-manager release workflow are included.

## Artifacts

| File | Description |
|---|---|
| `dist/wccs.wasm` | Release artifact, optimized with `-Oz`, no debug info |
| `dist/wccs.debug.wasm` | Optional debug artifact, produced by `--debug` |

Verified:

- The WebAssembly import table is empty, so it can be instantiated directly with an empty object `{}`.
- Exports `memory`, `malloc`, `free`, and all 14 public functions from `include/wccs.h`.
- Batch sampling and one-by-one sampling produce consistent results; identical parameters reproducibly yield identical sequences.
- Under the current Emscripten 7.0.1, the release artifact is **10,565 bytes**.

> Emscripten 4+ standalone exports use the original C symbol names (e.g. `wccs_sample`, `malloc`); some older versions use a leading underscore (e.g. `_wccs_sample`, `_malloc`). The build script is compatible with both forms; when calling, defer to the actual result of `WebAssembly.Module.exports()`.

## Building

Requirements:

- Node.js 18+ (only used by the build script and verification, not a WASM runtime dependency)
- Emscripten (verified on 7.0.1; the script is compatible with both old and new export naming)
- `emcc` on `PATH`, or the compiler path specified via the `EMCC` environment variable

```bash
node scripts/build.mjs
```

Debug build:

```bash
node scripts/build.mjs --debug
```

Custom compiler:

```bash
EMCC=/path/to/emcc node scripts/build.mjs
```

The script automatically extracts the public functions from `include/wccs.h`, syncs the export list, then checks the import table, export table, sampling results, batch/one-by-one consistency, and determinism. Any failed check exits with a non-zero status.

### Key build options

```text
-sSTANDALONE_WASM=1   Standalone WASM, no JS glue
-sPURE_WASI=1         Use the pure WASI memory-growth implementation to avoid env imports
--no-entry            Build a reactor/library, no program entry
-sALLOW_MEMORY_GROWTH=1
-sASSERTIONS=0
-Oz                   Release size optimization
-DWCCS_NO_HOST_IO=1    Remove host stderr diagnostic output under standalone
```

The standalone build uses the default `dlmalloc` and does not enable the experimental `emmalloc`, in order to preserve reliable memory allocation behavior.

## Testing
Use [TEST.html](TEST.html) for testing, or [TEST-zh.html](TEST-zh.html)

## Usage examples

### Browser / Deno

```js
const { instance } = await WebAssembly.instantiateStreaming(
  fetch("./dist/wccs.wasm"),
  {}
);
const ex = instance.exports;

const n = 4;
const weightsPtr = ex.malloc(n * 8);
if (!weightsPtr) throw new Error("malloc failed");
// Recreate the view after every malloc, to avoid views being invalidated by memory growth.
new BigUint64Array(ex.memory.buffer, weightsPtr, n).set([1n, 2n, 3n, 4n]);

const errPtr = ex.malloc(4);
if (!errPtr) throw new Error("malloc failed");
const err = () => new Int32Array(ex.memory.buffer, errPtr, 1)[0];

const ctx = ex.wccs_new_default(
  n, weightsPtr,
  3, 0n, 0n,
  1000, 42n, 0n,
  errPtr
);
if (!ctx) throw new Error(ex.wccs_error_string(err()));

const outPtr = ex.malloc(16 * 4);
if (!outPtr) throw new Error("malloc failed");
const count = ex.wccs_sample_batch(ctx, outPtr, 16, errPtr);
if (count !== 16) throw new Error(ex.wccs_error_string(err()));
const indices = Array.from(new Int32Array(ex.memory.buffer, outPtr, count));
console.log(indices);

ex.wccs_free(ctx);
ex.free(outPtr);
ex.free(errPtr);
ex.free(weightsPtr);
```

### Node.js

```js
const fs = require("node:fs");
const bytes = fs.readFileSync("dist/wccs.wasm");
const { instance } = await WebAssembly.instantiate(bytes, {});
console.log(instance.exports.wccs_abi_version()); // 1
```

## ABI and memory ownership

- `uint64_t` in parameters and return values is used as `BigInt` in JS.
- `int32_t` pointers (such as `err`, `out`) point into WASM linear memory; offsets must be used in bytes.
- Weights are a contiguous `uint64_t` array; sampling results are a contiguous `int32_t` array.
- Contexts created by `wccs_new` / `wccs_new_default` must be freed by `wccs_free`.
- Buffers allocated via `malloc` on the JS side must be freed by the `free` of the same instance.
- After memory growth is enabled, any `malloc` may replace the underlying `ArrayBuffer`; `TypedArray` views must be recreated after every allocation.
- `wccs_error_string` returns a pointer to an internal static string in WASM; do not free it.
- A `wccs_ctx` is not thread-safe; use independent contexts in parallel and assign different `stream_id`s.
- Standalone mode has no host stderr, so the warning text of `wccs_stream_check(1)` is omitted; the conflict error return value of mode 2 is unchanged.

For the detailed contract, see docs/ABI.md and docs/CONTRACT.md.

## Upstream fixed-vector discrepancy

The SHA-256 of the first 100 sampling results given in the upstream 1.0.3 documentation is:

```text
30776469ff25ee678e297c43e0bdaadb352340f6b53fcb0587d091209f08ba68
```

But building a native MinGW program with the unmodified `src/wccs.c` from upstream `v1.0.3` actually outputs:

```text
b0f0a71c8f4b1f341674a0d9aac0d041f560dcd936bb6ca96f49b768d2d936e5
```

The WASM artifact in this repository matches the native result, indicating that the discrepancy comes from a pre-existing inconsistency between the upstream documentation and implementation, not from the packaging process. To avoid silently modifying the upstream algorithm, this repository keeps the actual sequence as the regression baseline and explicitly reports this discrepancy on every build. The build script also verifies batch and one-by-one sampling consistency, so it will not treat the incorrect hash from the documentation as a pass condition.

Reproduction parameters:

```text
seed=42, stream_id=0, n=10, w=all 1,
L=3, beta_q=0, alpha_q=0, R=1000, count=100
Hash input: 100 indices, each index encoded as one uint8 byte
```

## Project trimming notes

Relative to the full upstream repository, this project removes:

- CMake native shared/static libraries, installation, and pkg-config/CMake package configuration.
- C++, Rust, Python, C# and Node native bindings, as well as Java/Android/Apple/Flutter tooling.
- Cross-language tests, native tests, and the duplicated `single_header` / `single_source` amalgamation.
- Native SDK build directories, release artifacts, and documentation unrelated to standalone.

The only necessary adaptation to the C core is `WCCS_NO_HOST_IO`: the standalone build does not link host stderr, eliminating imports such as the WASI `fd_write`; the algorithm, ABI, and sampling logic are unchanged. `work.zh.md` and `Source.md` are kept as the upstream references consulted for this trimming and packaging.

## Directory structure

```text
include/wccs.h          Public C ABI
src/wccs.c              WCCS 1.0.3 C core
scripts/build.mjs       Compilation, ABI checks, and sampling verification
docs/ABI.md             ABI description
docs/CONTRACT.md        Behavioral contract
dist/wccs.wasm          Built release artifact
VERSION                 Upstream version 1.0.3
LICENSE                 Apache-2.0
```

## License

This project inherits the upstream LICENSE. Upstream WCCS copyright is owned by its authors.

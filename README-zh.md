# WCCS Emscripten Standalone

基于 **WCCS 1.0.3** 的独立 WebAssembly 构建，交付一个零导入、无 JavaScript 胶水的 `wccs.wasm`。

- **上游项目**：[Yuanyuan5510/WCCS](https://github.com/Yuanyuan5510/WCCS)
- **上游版本**：`1.0.3`（C ABI 1）
- **上游许可证**：Apache-2.0，见 [LICENSE](LICENSE)
- **本仓库定位**：只保留 WCCS 的 C 核心、公开 ABI 与 standalone WASM 构建；不包含原生 SDK、语言绑定或包管理器发布流程。

## 产物

| 文件 | 说明 |
|---|---|
| `dist/wccs.wasm` | 发布产物，`-Oz` 优化，无调试信息 |
| `dist/wccs.debug.wasm` | 可选调试产物，由 `--debug` 生成 |

已验证：

- WebAssembly 导入表为空，可用空对象 `{}` 直接实例化。
- 导出 `memory`、`malloc`、`free` 和 `include/wccs.h` 中全部 14 个公开函数。
- 批量抽样与逐次抽样结果一致，相同参数可重复得到相同序列。
- 当前 Emscripten 7.0.1 下发布产物为 **10,565 字节**。

> Emscripten 4+ 的 standalone 导出使用 C 符号原名（如 `wccs_sample`、`malloc`）；部分旧版本使用前导下划线（如 `_wccs_sample`、`_malloc`）。构建脚本兼容两种形式，调用时应以 `WebAssembly.Module.exports()` 的实际结果为准。

## 构建

要求：

- Node.js 18+（仅用于构建脚本和验证，不是 WASM 运行时依赖）
- Emscripten（已在 7.0.1 上验证；脚本兼容新旧导出命名）
- `emcc` 在 `PATH` 中，或通过 `EMCC` 环境变量指定编译器路径

```bash
node scripts/build.mjs
```

调试构建：

```bash
node scripts/build.mjs --debug
```

自定义编译器：

```bash
EMCC=/path/to/emcc node scripts/build.mjs
```

脚本会从 `include/wccs.h` 自动提取公开函数，同步导出列表，然后检查导入表、导出表、抽样结果、批量/逐次一致性和确定性。任何检查失败都会以非零状态退出。

### 关键构建选项

```text
-sSTANDALONE_WASM=1  独立 WASM，不生成 JS 胶水
-sPURE_WASI=1        使用纯 WASI 内存增长实现，避免 env 导入
--no-entry           构建 reactor/库，不生成程序入口
-sALLOW_MEMORY_GROWTH=1
-sASSERTIONS=0
-Oz                  发布体积优化
-DWCCS_NO_HOST_IO=1    standalone 下移除宿主 stderr 诊断输出
```

 standalone 构建使用默认 `dlmalloc`，未启用实验性的 `emmalloc`，以保留可靠的内存分配行为。

## 测试
使用[TEST.html](TEST.html)进行测试或者[TEST-zh.html](TEST-zh.html)

## 使用示例

### 浏览器 / Deno

```js
const { instance } = await WebAssembly.instantiateStreaming(
  fetch("./dist/wccs.wasm"),
  {}
);
const ex = instance.exports;

const n = 4;
const weightsPtr = ex.malloc(n * 8);
if (!weightsPtr) throw new Error("malloc failed");
// 每次 malloc 后都重新创建视图，避免内存增长导致视图失效。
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

## ABI 与内存所有权

- 参数和返回值中的 `uint64_t` 在 JS 中使用 `BigInt`。
- `int32_t` 指针（如 `err`、`out`）指向 WASM 线性内存，偏移量必须按字节使用。
- 权重是连续 `uint64_t` 数组；抽样结果是连续 `int32_t` 数组。
- `wccs_new` / `wccs_new_default` 创建的上下文必须由 `wccs_free` 释放。
- JS 侧通过 `malloc` 分配的缓冲区必须由同一个实例的 `free` 释放。
- 启用内存增长后，任何 `malloc` 都可能替换底层 `ArrayBuffer`；必须在每次分配后重新创建 `TypedArray` 视图。
- `wccs_error_string` 返回 WASM 内部静态字符串指针，不要释放。
- 一个 `wccs_ctx` 不是线程安全的；并行使用独立上下文，并分配不同的 `stream_id`。
- standalone 模式没有宿主 stderr，`wccs_stream_check(1)` 的警告文本被省略；模式 2 的冲突错误返回值保持不变。

详细契约见 [docs/ABI.md](docs/ABI.md) 与 [docs/CONTRACT.md](docs/CONTRACT.md)。

## 上游固定向量差异

上游 1.0.3 文档给出的前 100 个抽样结果 SHA-256 为：

```text
30776469ff25ee678e297c43e0bdaadb352340f6b53fcb0587d091209f08ba68
```

但使用上游 `v1.0.3` 的未修改 `src/wccs.c` 构建原生 MinGW 程序，实际输出为：

```text
b0f0a71c8f4b1f341674a0d9aac0d041f560dcd936bb6ca96f49b768d2d936e5
```

本仓库的 WASM 产物与原生结果一致，说明差异来自上游文档与实现的既有不一致，而非打包过程。为避免悄悄修改上游算法，本仓库保留实际序列作为回归基线，并在每次构建时明确报告该差异。构建脚本同时验证批量与逐次抽样一致，因此不会把文档中的错误散列当作通过条件。

复现参数：

```text
seed=42, stream_id=0, n=10, w=all 1,
L=3, beta_q=0, alpha_q=0, R=1000, count=100
散列输入：100 个索引，每个索引编码为一个 uint8 字节
```

## 项目裁剪说明

相对上游完整仓库，本项目移除了：

- CMake 原生动态库/静态库、安装与 pkg-config/CMake 包配置。
- C++、Rust、Python、C#、Node 原生绑定，以及 Java/Android/Apple/Flutter 工具。
- 跨语言测试、原生测试和重复的 `single_header` / `single_source`  amalgamation。
- 原生 SDK 构建目录、发布产物和与 standalone 无关的文档。

C 核心唯一必要适配是 `WCCS_NO_HOST_IO`：standalone 构建不链接宿主 stderr，以消除 WASI `fd_write` 等导入；算法、ABI 和抽样逻辑不变。`work.zh.md` 与 `Source.md` 保留为本次裁剪和打包所参考的上游资料。

## 目录结构

```text
include/wccs.h          公开 C ABI
src/wccs.c              WCCS 1.0.3 C 核心
scripts/build.mjs       编译、ABI 检查和抽样验证
docs/ABI.md             ABI 说明
docs/CONTRACT.md        行为契约
dist/wccs.wasm          已构建的发布产物
VERSION                上游版本 1.0.3
LICENSE                Apache-2.0
```

## 许可证

本项目继承上游 [Apache License 2.0](LICENSE)。WCCS 上游版权归其作者所有。

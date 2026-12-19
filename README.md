**English** | [中文](#chinese)

<a id="top"></a>

# CompressKit

A small C++17 laboratory for classic lossless compression algorithms. It is meant for reading, testing, and comparing implementations—not for replacing production compressors such as Zstandard.

Documentation: <https://holtwood-projects.github.io/compress-kit/>

## Included algorithms

- Huffman coding (`HFM2`)
- Arithmetic coding (`AEN2`)
- Range coding (`RCN2`)
- Run-length encoding (`RLE2`)
- LZSS dictionary compression (`LZS2`)

The tools share the same command shape:

```bash
<binary> <encode|decode> <input> <output>
```

Streams use a small binary container with a magic number, serialized coding data, and a CRC-32 trailer. Decoders check boundaries and reject unsupported legacy formats. The exact format is documented on the documentation site.

## Build and try

```bash
git clone https://github.com/holtwood-projects/compress-kit.git
cd compress-kit

make build
make test
```

Round-trip a file with Huffman coding:

```bash
printf "Hello CompressKit\n" > input.txt
./build/huffman_cpp encode input.txt output.huf
./build/huffman_cpp decode output.huf restored.txt
diff input.txt restored.txt
```

Other binaries follow the same pattern: `arithmetic_cpp`, `rangecoder_cpp`, `rle_cpp`, and `lzss_cpp`.

## Repository layout

```text
algorithms/
  huffman/cpp/     Huffman CLI
  arithmetic/cpp/  arithmetic coding CLI
  range/cpp/       range coding CLI
  rle/cpp/         run-length encoding CLI
  lzss/cpp/        LZSS CLI
  shared/cpp/      shared bit I/O, serialization, frequency tables, CLI helpers
docs/              VitePress documentation
tests/             corpora, unit tests, CLI smoke tests
```

## Development

```bash
make build      # build all CLIs
make test       # unit and smoke tests
make lint       # clang-format check
make sanitize   # ASan/UBSan checks
```

The project has no third-party runtime dependencies beyond the C++ standard library and CMake toolchain. Encode input must be below 1 GiB; decode output is capped at 1 GiB, and compressed decode input must be below 8 GiB.

## License

[MIT](LICENSE)

---

<a id="chinese"></a>
[English](#top) | **中文**

# CompressKit

一个用 C++17 写的经典无损压缩算法练习库，适合阅读、测试和比较不同实现。它不是 Zstandard 那样的生产级压缩器。

文档站：<https://holtwood-projects.github.io/compress-kit/>

## 包含的算法

- Huffman 编码（`HFM2`）
- 算术编码（`AEN2`）
- 区间编码（`RCN2`）
- RLE 行程编码（`RLE2`）
- LZSS 字典压缩（`LZS2`）

所有命令行工具使用同一种调用方式：

```bash
<binary> <encode|decode> <input> <output>
```

压缩流使用统一的二进制容器：魔数、算法所需的序列化数据，以及末尾 CRC-32 校验。解码器会做边界检查，并拒绝不支持的旧格式。格式细节见文档站。

## 构建和试用

```bash
git clone https://github.com/holtwood-projects/compress-kit.git
cd compress-kit

make build
make test
```

用 Huffman 做一次往返验证：

```bash
printf "Hello CompressKit\n" > input.txt
./build/huffman_cpp encode input.txt output.huf
./build/huffman_cpp decode output.huf restored.txt
diff input.txt restored.txt
```

其他二进制分别是 `arithmetic_cpp`、`rangecoder_cpp`、`rle_cpp` 和 `lzss_cpp`，用法相同。

## 仓库结构

```text
algorithms/
  huffman/cpp/     Huffman CLI
  arithmetic/cpp/  算术编码 CLI
  range/cpp/       区间编码 CLI
  rle/cpp/         行程编码 CLI
  lzss/cpp/        LZSS CLI
  shared/cpp/      位读写、序列化、频率表和 CLI 公共代码
docs/              VitePress 文档
tests/             测试语料、单元测试和 CLI 冒烟测试
```

## 开发

```bash
make build      # 构建全部 CLI
make test       # 单元测试和冒烟测试
make lint       # clang-format 检查
make sanitize   # ASan/UBSan 检查
```

项目只依赖 C++ 标准库和 CMake 工具链，没有第三方运行时依赖。编码输入必须小于 1 GiB，解码输出上限也是 1 GiB，解码时的压缩输入必须小于 8 GiB。

## 许可证

[MIT](LICENSE)

[English](/README.md) | [中文](/README.zh_CN.md)

# llama-cpp-python-wheels

本仓库**不维护上游源码**，仅用于在 [Releases](https://github.com/Qhbee/llama-cpp-python-wheels/releases) 里发布**自行构建**的 `llama-cpp-python` **预编译 wheel**，
仅供特定机型快速安装，避免从 PyPI / 其它索引拉到的 wheel 与本地环境不兼容。

## 必备条件

- **操作系统**：须为 **Linux x86_64**，且为基于 **glibc** 的常见发行版（如 RHEL、Ubuntu 等）；**不适用**基于 **musl** 的发行版（如 Alpine）。
- **硬件/计算环境**：**纯 CPU**（需 **AVX2**），**无 CUDA**（非 GPU / cuBLAS 版 wheel）。
- **Python**：**CPython 3.12**（wheel 标签 `cp312`）。

**兼容性说明**：
至少需与构建机 **glibc 环境相近、CPU 指令集一致**。若 glibc 更旧或 CPU 更弱，**不保证**仍能加载运行，请在目标环境自行验证。

## 为什么要有这个仓库（个人原因）

部署个人项目时，我尝试过用 `uv sync` 等方式从 PyPI 拉到的 Linux wheel，以及官方 Release 里这颗文件名含 `linux_x86_64` 的 wheel：
https://github.com/abetlen/llama-cpp-python/releases/download/v0.3.19/llama_cpp_python-0.3.19-cp312-cp312-linux_x86_64.whl 。

但是他们装上去以后，其内部的 `libllama.so` 实际依赖的是 **`libc.musl-x86_64.so.1`**，
在常见 **glibc** 发行版机器上会报错（例如 `Failed to load shared library ... libc.musl-x86_64.so.1: cannot open shared object file`）。

**只能在本机 `--no-binary` 从源码编译一版**，得到正确链接 `libc.so.6` 的 `.so`，再打成 wheel 上传 **GitHub Release**，以后安装时可固定使用自己的直链：
https://github.com/Qhbee/llama-cpp-python-wheels/releases/download/v0.3.19/llama_cpp_python-0.3.19-cp312-cp312-linux_x86_64.whl 。

## 验证 wheel 是否适合本机 glibc

```bash
readelf -d path/to/site-packages/llama_cpp/lib/libllama.so | grep NEEDED
```

- 期望看到 **`libc.so.6`**（glibc）。
- 若出现 **`libc.musl-x86_64.so.1`**，则为 **musl** 链，不适合普通 glibc 服务器。

## 免责声明

Release 里的 wheel 是 **按特定环境构建的制品**，**不保证**在任意 Linux 都能用，生产请以目标机实测为准。

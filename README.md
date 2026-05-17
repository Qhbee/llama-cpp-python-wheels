[English](/README.md) | [中文](/README.zh_CN.md)

# llama-cpp-python-wheels

This repository **does not maintain upstream source code**. It only publishes **self-built**, **precompiled wheels** for `llama-cpp-python` under [Releases](https://github.com/Qhbee/llama-cpp-python-wheels/releases),
for quick installs on **specific machines**, and to avoid wheels pulled from PyPI or other indexes that **do not match** the local environment.

## Requirements

- **OS**: Must be **Linux x86_64** on a common **glibc**-based distro (e.g. RHEL, Ubuntu, etc.). **Not** for **musl**-based distros (e.g. Alpine).
- **Hardware**: **CPU only** (requires **AVX2**), **no CUDA** (not a GPU / cuBLAS wheel).
- **Python**: **CPython 3.12** (wheel tag `cp312`).

**Compatibility**: Expect something close to the build host in **glibc environment and CPU ISA**. If glibc is older or the CPU is weaker, loading is **not guaranteed** to succeed—verify on the target system yourself.

## Why this repo exists (personal note)

When deploying a personal project, I tried the Linux wheels pulled from PyPI via `uv sync` (and similar), as well as this official Release wheel whose filename contains `linux_x86_64`:
https://github.com/abetlen/llama-cpp-python/releases/download/v0.3.19/llama_cpp_python-0.3.19-cp312-cp312-linux_x86_64.whl .

But after installing them, the bundled `libllama.so` actually depends on **`libc.musl-x86_64.so.1`**,
which fails on typical **glibc** distros (e.g. `Failed to load shared library ... libc.musl-x86_64.so.1: cannot open shared object file`).

**The only fix was to build from source on the machine** with `--no-binary`, producing `.so` files correctly linked to **`libc.so.6`**, then `pip wheel` and upload to **GitHub Release** so later installs can keep using your own direct URL:
https://github.com/Qhbee/llama-cpp-python-wheels/releases/download/v0.3.19/llama_cpp_python-0.3.19-cp312-cp312-linux_x86_64.whl .

## Verifying a wheel against your glibc

```bash
readelf -d path/to/site-packages/llama_cpp/lib/libllama.so | grep NEEDED
```

- You should see **`libc.so.6`** (glibc).
- If **`libc.musl-x86_64.so.1`** appears, it is **musl-linked** and unsuitable for a normal glibc server.

## Disclaimer

Wheels in Releases are **built for a specific environment**; they are **not** guaranteed to work on every Linux install. For production, **test on the target machine**.

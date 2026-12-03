# Compatibility matrix / 兼容矩阵

This matrix lists the build targets for the OpenCV 5.1.0 upgrade. CI runs
native tests, real-model OCR, HTTP/API regression, malformed-input tests, ABI
checks, and packaging on the listed baselines.

本表列出 OpenCV 5.1.0 升级的构建目标。CI 在各基线上执行原生测试、真实模型 OCR、
HTTP/API 回归、异常输入、ABI 检查和打包。

| Artifact / 产物 | Architecture | Build and runtime baseline / 构建与运行基线 | OpenCV | Verification / 验证 |
| --- | --- | --- | --- | --- |
| `windows-x64` | x86-64 | Windows Server 2022 CI target, Windows 10/11 x64 runtime target | 5.1.0 | Windows 10 x64 local build and OCR regression passed |
| `linux-x64` | x86-64 | Ubuntu 20.04, glibc 2.31 | 5.1.0 | CI validation pending |
| `linux-arm64-uos20` | AArch64 | Debian 10, glibc 2.28, GCC 8.3; UOS 20 ABI baseline | 5.1.0 | CI and UOS 20 validation pending |
| `macos-arm64` | Apple Silicon | macOS 15 CI, deployment target macOS 12.0 | 5.1.0 | CI validation pending |
| Docker `linux/amd64` | x86-64 | Ubuntu 20.04 runtime image, non-root user | 5.1.0 | CI/Compose validation pending |

Source builds require a C++17 compiler and OpenCV 5.1.0. The release build
uses the dependency set pinned in `dependencies.lock.json`.

源码构建要求 C++17 编译器和 OpenCV 5.1.0。发布构建使用
`dependencies.lock.json` 锁定的依赖版本。

Linux packages bundle OpenCV, `libstdc++.so.6`, and `libgcc_s.so.1`, but do not
bundle glibc or the ELF loader. The target machine must use the same CPU
architecture and a glibc version no older than the artifact baseline. macOS
artifacts are ad-hoc signed rather than notarized; Gatekeeper policy may require
an explicit local approval. Windows packages bundle the VC143 runtime but still
depend on standard Windows system components.

Linux 包内包含 OpenCV、`libstdc++.so.6` 和 `libgcc_s.so.1`，但不打包 glibc 与
ELF 加载器；目标机必须架构一致，且 glibc 不低于产物基线。macOS 产物使用 ad-hoc
签名而非 Apple 公证，Gatekeeper 策略可能需要用户明确放行。Windows 包包含 VC143
运行库，但仍依赖标准 Windows 系统组件。

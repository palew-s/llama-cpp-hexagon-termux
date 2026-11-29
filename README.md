llama.cpp Hexagon NPU Termux 预编译全量包 / Prebuilt Package

**🌐 语言 / Language:** 简体中文 | [English](README_EN.md)

---

中文说明

在 Android 非 Root 环境下，通过 Termux 调用高通骁龙 Hexagon NPU 运行 llama.cpp 的全架构预编译包。

📌 项目简介

本项目提供了一个基于最新 llama.cpp 交叉编译的全量包，内置了全架构 NPU 固件及底层 FastRPC 依赖库，旨在帮助开发者在 Termux 中实现低功耗、高能效的本地大模型推理。

· 测试机型：真我 GT6 (骁龙 8 Gen 3, Hexagon v75)
· 系统环境：Android 14 (未 Root)
· 运行框架：Termux + Shizuku

⚡️ 性能实测

· 模型：4B Q4_0 (约 2.5GB)
· 生成速度：13.21 t/s
· 对比：相较 Vulkan 后端 (最高 8 t/s)，速度提升约 65%，且手机仅处于温热状态，无明显降频卡顿。

📦 包含内容

· llama-server 和 llama-cli 预编译二进制文件。
· 全架构高通 NPU 固件：libggml-htp-v73.so (8 Gen 2)、v75.so (8 Gen 3)、v79/v81.so (8 Elite 等)。
· 底层 FastRPC 驱动库：libcdsprpc.so、libvmmem.so、vendor.qti.hardware.dsp@1.0.so 等。

🚀 快速开始

1. 准备模型
必须使用 Q4_0 量化格式的 GGUF 模型。其他格式（如 Q4_K_M）无法被 NPU 后端识别，会报错闪退。

2. Shizuku 权限绕过 (极其重要)
由于 Android SELinux 限制，DSP 拒绝从 App 私有目录加载固件。

· 安装并激活 Shizuku。
· 使用 MT 管理器（赋予 Shizuku 权限），将 my_npu_app/lib/ 目录下的所有 .so 文件，复制到系统的 /data/local/tmp/ 目录中。
  (如跳过此步，100% 报错 0x80000406)

3. 启动服务
解压包体，在 Termux 中执行以下命令：

4. 连接前端
启动成功后，可使用 SillyTavern (酒馆) 或 Chatbox 等第三方客户端，连接 API 接口：http://127.0.0.1:9932/v1。
(注：自带的 WebUI 因官方架构变更大概率白屏，请使用第三方客户端。)

⚠️ 避坑指南 (FAQ)

· 为什么一定要在电脑上交叉编译？ 因为 NPU 固件 (libggml-htp-*.so) 需要高通的 Hexagon SDK 工具链，Termux 环境无法直接编译。
· 关于 --no-host：Termux 无法正确获取 NPU 内存映射，不加此参数会导致 fastrpc_mmap failed 崩溃。
· 模型爆内存：如果跑 7B 模型崩溃，可以把 -ngl 99 改小（如 -ngl 25），让 CPU 和 NPU 混合推理。

---

English Description

A pre-compiled package for running llama.cpp on Qualcomm Snapdragon Hexagon NPU via Termux on non-rooted Android devices.

📌 Overview

This project provides a universal pre-built package cross-compiled from the latest llama.cpp. It includes NPU firmware for multiple architectures and necessary FastRPC driver libraries, enabling low-power, high-efficiency local LLM inference in Termux.

· Test Device: Realme GT6 (Snapdragon 8 Gen 3, Hexagon v75)
· OS: Android 14 (Non-Root)
· Environment: Termux + Shizuku

⚡️ Performance

· Model: 4B Q4_0 (~2.5GB)
· Generation Speed: 13.21 t/s
· Comparison: ~65% faster than the Vulkan backend (max 8 t/s), with minimal heat generation and no thermal throttling.

📦 Contents

· Pre-compiled llama-server and llama-cli.
· Multi-arch Hexagon Firmware: libggml-htp-v73.so (8 Gen 2), v75.so (8 Gen 3), v79/v81.so (8 Elite, etc.).
· FastRPC Driver Libraries: libcdsprpc.so, libvmmem.so, vendor.qti.hardware.dsp@1.0.so, etc.

🚀 Quick Start

1. Model Requirement
You MUST use Q4_0 quantized GGUF models. Other formats (like Q4_K_M) are not supported by the NPU backend.

2. Shizuku Bypass (Crucial)
Due to Android SELinux restrictions, the DSP refuses to load firmware from the app's private directory.

· Install and activate Shizuku.
· Using MT Manager (with Shizuku permission), copy ALL .so files from my_npu_app/lib/ to the system's /data/local/tmp/ directory.
  (Skipping this step will result in error 0x80000406)

3. Start Server
Extract the package and run in Termux:

4. Connect Frontend
Once started, use third-party clients like SillyTavern or Chatbox to connect to the API: http://127.0.0.1:9932/v1.
(Note: The built-in WebUI may display a blank page due to upstream architecture changes. Please use third-party clients via API.)

⚠️ FAQ

· Why cross-compile on PC? The NPU firmware (libggml-htp-*.so) requires the Qualcomm Hexagon SDK toolchain, which is unavailable in Termux.
· About --no-host: Termux fails to fetch proper NPU memory mapping. Omitting this flag causes a fastrpc_mmap failed crash.

---

Created with extreme perseverance. Enjoy the NPU speed!

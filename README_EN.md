
llama.cpp Hexagon NPU Termux Prebuilt Package

**🌐 Language:** [简体中文](README.md) | English

---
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


llama.cpp Hexagon NPU Termux Prebuilt Package

**🌐 Language:** [简体中文](README.md) | English

A pre-compiled package for running llama.cpp on Qualcomm Snapdragon Hexagon NPU via Termux on non-rooted Android devices.

📌 Overview

This project provides a universal pre-built package cross-compiled from the latest llama.cpp. It includes multi-arch NPU firmware and necessary FastRPC driver libraries.

· Test Device: Realme GT6 (Snapdragon 8 Gen 3, Hexagon v75)
· OS: Android 14 (Non-Root)
· RAM: 16GB Physical + 12GB Virtual RAM (Crucial for extreme context length)
· Environment: Termux + Shizuku
· 🌟 No Compilation Needed: This repo provides the prebuilt binaries. You can skip the painful WSL cross-compilation and just download and run.

---

🔬 Core Tech: Breaking the 4GB Limit

The main obstacle for on-device LLMs is the physical IOVA addressing limit. A single Hexagon NPU session is typically capped at ~4GB, making it impossible to load larger models or long contexts.

Our Solution (Multiple Virtual Devices):
By setting GGML_HEXAGON_NDEV=4 and passing --device HTP0,HTP1,HTP2,HTP3, we establish 4 FastRPC sessions. This perfectly splits and maps the model data, completely bypassing the 4GB addressing limit.

⚠️ Hardware Limitation: Testing shows that setting 5, 6, 7, or 8 devices will cause the underlying driver to throw an error. 4 virtual devices (HTP0-3) is the absolute software concurrent limit on Android.

With a massive 28GB total RAM pool, even if memory swapping occurs during long-text generation, the NPU maintains fast data reading, preventing any cliff-like speed drops.

---

⚡️ Extreme Performance (Tested)

· Model: Mistral 7B & Qwen 4B (Q4_0)
· Parameters: -ngl 99 (Full NPU) + -c 8192 + 4 Virtual Devices

Test Reports:

1. 4B Stress Test: With ~1300 prompt tokens, the model generated 5229 tokens (Total load ~6600 tokens) at a stable 10.69 t/s. Prefill speed reached 993 t/s.
2. 7B Max Load Test: With a 2360-token prompt, generated 4070 tokens. The total token count hit 8191 exactly, triggering the context truncation limit (truncated = 1), while maintaining a stable 5.50 t/s with zero OOM crashes.

· ⚠️ Thermal Warning: Maxing out 4 virtual devices and Full NPU extracts every drop of computing power. Extreme workloads will cause severe heating and thermal throttling. Bypass charging and a physical cooling fan are highly recommended.

---

📦 Contents

· Pre-compiled llama-server and llama-cli.
· Multi-arch Hexagon Firmware: libggml-htp-v73.so (8 Gen 2), v75.so (8 Gen 3), v79/v81.so (8 Elite, etc.).
· FastRPC Driver Libraries: libcdsprpc.so, libvmmem.so, vendor.qti.hardware.dsp@1.0.so, etc.

---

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
Once started, connect via API: http://127.0.0.1:9932/v1. (Please set Context Size to 8192 in your client).

---

⚠️ FAQ

· Why cross-compile on PC? The NPU firmware requires the Qualcomm Hexagon SDK toolchain. You don't need to compile; just use this repo.
· About --no-host: Bypasses IOVA limits in Termux.
· About "Fake" Context Limits: You can start the server with -c 16384, but this is just lazy allocation. Once the real load approaches 8000 tokens, physical memory will be stressed. For absolute stability, use 8192 as the upper limit.
· Low RAM Devices: If your phone has less than 12GB RAM, enable "Memory Extension/Virtual RAM" in settings, or the system will kill the 7B model due to OOM.

---

Created with extreme perseverance. Enjoy the NPU speed!

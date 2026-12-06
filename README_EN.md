
llama.cpp Hexagon NPU Termux Prebuilt Package


**🌐 Language:**
[简体中文](README.md) | English

A pre-compiled package for running llama.cpp on Qualcomm Snapdragon Hexagon NPU via Termux on non-rooted Android devices. (Note: If your device is already rooted, you can directly modify system permissions; this bypass method is unnecessary.)

📌 Overview

This project provides a universal pre-built package cross-compiled from the latest llama.cpp. It includes multi-arch NPU firmware and necessary FastRPC driver libraries.

· Tested Device: Realme GT6 (Snapdragon 8 Gen 3, Hexagon v75)
· OS: Android 14 (Non-Root)
· Environment: Termux + Privilege Escalation (e.g., Shizuku)
· 🌟 No Compilation Needed: This repo provides the prebuilt binaries. You can skip the painful WSL cross-compilation and just download and run.

---

🔬 Core Tech: Breaking the 4GB Limit

The main obstacle for on-device LLMs is the physical IOVA addressing limit. A single Hexagon NPU session is typically capped at ~4GB, making it impossible to load larger models or long contexts.

Our Solution (Multiple Virtual Devices):
By setting GGML_HEXAGON_NDEV=4 and passing --device HTP0,HTP1,HTP2,HTP3, we establish 4 FastRPC sessions. This perfectly splits and maps the model data, completely bypassing the 4GB addressing limit.

⚠️ Hardware Limitation: Testing shows that setting 5, 6, 7, or 8 devices will cause the underlying driver to throw an error. 4 virtual devices (HTP0-3) is the absolute software concurrent limit on Android.

With a sufficient memory pool (Physical RAM + Virtual RAM), even if memory swapping occurs during long-text generation, the NPU maintains fast data reading, preventing any cliff-like speed drops.

---

⚡️ Extreme Performance (Tested)

· Tested Models: Mistral 7B (Q4_0) & Qwen 4B (Q4_0)
· Parameters: -ngl 99 (Full NPU) + -c 8192 + 4 Virtual Devices
· Test Environment: Realme GT6 (16GB Physical + 12GB Virtual RAM)

Test Reports:

1. 4B Stress Test: With ~1300 prompt tokens, the model generated 5229 tokens (Total load ~6600 tokens) at a stable 10.69 t/s. Prefill speed reached 993 t/s.
2. 7B Max Load Test: With a 2360-token prompt, generated 4070 tokens. The total token count hit 8191 exactly, triggering the context truncation limit (truncated = 1), while maintaining a stable 5.50 t/s with zero OOM crashes.

· ⚠️ Thermal Warning: Maxing out 4 virtual devices and Full NPU extracts every drop of computing power. Extreme workloads will cause severe heating and thermal throttling. Bypass charging and a physical cooling fan are highly recommended.

---

📦 Contents

· Pre-compiled llama-server and llama-cli.
· Theoretically Supported Hexagon Firmware: libggml-htp-v73.so (8 Gen 2), v75.so (8 Gen 3), v79/v81.so (8 Elite, etc.). (Note: Only tested on Snapdragon 8 Gen 3 (v75). Other architectures are theoretically compatible but may be blocked by OEM SELinux policies.)
· FastRPC Driver Libraries: libcdsprpc.so, libvmmem.so, vendor.qti.hardware.dsp@1.0.so, etc.

---

🚀 Quick Start

1. Model Requirement

· Officially Recommended: Q4_0 (Native NPU operator, theoretically lowest memory footprint, most stable for extreme long contexts).
· Extended Support (Tested & Excellent): Q4_K_M format can also start successfully, and its generation speed is comparable to Q4_0! Tested on Qwen 4B, K_M achieved a generation speed of 12.03 t/s (at ~3000 token load) with zero errors.

*⚠️ Reminder: Although K_M runs fast, its file size is larger than Q4_0. When running 7B models and forcing long contexts over 8000 tokens, K_M is highly likely to trigger OOM crashes due to physical memory limits. Therefore, use K_M freely for 4B models or lower; switch back to Q4_0 for 7B models.

(Note: Limited by sample size, only Qwen 4B and Mistral 7B in Q4_0 and Q4_K_M were verified. Other formats like Q8_0 or IQ4_XS are untested, compatibility not guaranteed.)

2. Privilege Escalation & Firmware Injection (Crucial)
Due to strict Android SELinux restrictions, the DSP refuses to load firmware from the app's private directory in a non-root environment. You must obtain Shell privileges to copy the firmware.

· Escalate Privileges: Use tools like Shizuku to gain shell-level access.
· Inject Firmware: Use a terminal or file manager with shell access (e.g., MT Manager granted with Shizuku permission, or any other similar tool) to copy ALL .so files from my_npu_app/lib/ to the system's /data/local/tmp/ directory.
  (Skipping this step will result in error 0x80000406)

3. Start Server
Extract the package and run in Termux:

4. Connect Frontend
Once started, connect via API: http://127.0.0.1:9932/v1  . (Please set Context Size to 8192 in your client).

---

⚠️ FAQ

· Why cross-compile on PC? The NPU firmware requires the Qualcomm Hexagon SDK toolchain. You don't need to compile; just use this repo.
· About --no-host: Bypasses IOVA limits in Termux.
· About "Fake" Context Limits: You can start the server with -c 16384, but this is just lazy allocation. Once the real load approaches 8000 tokens, physical memory will be stressed. For absolute stability, use 8192 as the upper limit.
· Low RAM Devices: If your phone has less than 12GB RAM, enable "Memory Extension/Virtual RAM" in settings, or the system will kill the 7B model due to OOM.
· System Compatibility: Even with Shell privileges, OEM restrictions remain. If you encounter Permission denied on strict systems, it means the path is completely blocked.

---

Created with extreme perseverance. Enjoy the NPU speed!

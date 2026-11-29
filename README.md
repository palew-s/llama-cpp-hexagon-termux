
llama.cpp Hexagon NPU Termux 预编译全量包 / Prebuilt Package

**🌐 语言 / Language:** 简体中文 | [English](README_EN.md)

---

中文说明

在 Android 非 Root 环境下（注：若你的设备已 Root，直接修改系统底层权限即可，无需查看本绕过方案），通过 Termux 调用高通骁龙 Hexagon NPU 运行 llama.cpp 的全架构预编译包。

📌 项目简介

本项目提供了一个基于最新 llama.cpp 交叉编译的全量包，内置了全架构 NPU 固件及底层 FastRPC 依赖库，旨在帮助开发者在 Termux 中实现低功耗、高能效的本地大模型推理。

· 实测机型：真我 GT6 (骁龙 8 Gen 3, Hexagon v75)
· 测试系统：Android 14 (未 Root)
· 运行框架：Termux + 提权路径 (如 Shizuku)
· 🌟 前人栽树，后人乘凉：本项目已提供编译好的全量包，你不需要再经历痛苦的 WSL 交叉编译和底层依赖补全，直接下载解压即可使用！

---

🔬 核心技术解析：为什么手机能跑长上下文大模型？

在端侧运行大模型，最大的阻碍是物理寻址空间（IOVA）限制。高通 Hexagon NPU 默认的单会话寻址空间通常被限制在 4GB 左右，这意味着你根本无法加载稍大的模型和长上下文。

我们的破局方案（多虚拟设备并发）：
高通底层驱动允许将单物理 NPU 切分为多个虚拟逻辑设备。通过设置 GGML_HEXAGON_NDEV=4，并传入 --device HTP0,HTP1,HTP2,HTP3，我们在软件层面建立了 4 个 FastRPC 会话，将模型数据完美切分映射。

⚠️ 底层限制排雷：经实测，若设置 5、6、7、8 个虚拟设备，底层驱动会直接抛 Error 拒绝加载。4 个虚拟设备（HTP0-3）是当前 Android 系统下的软件并发上限。

同时，得益于测试机充足的内存池（物理内存+虚拟内存扩展），即便在长文本生成时触发了底层内存交换，NPU 依然能快速完成数据的读取与计算，彻底告别断崖式掉速。

---

⚡️ 极限性能实测 (Tested)

· 模型：Mistral 7B & Qwen 4B (Q4_0 格式)
· 测试参数：-ngl 99 (全量 NPU) + -c 8192 (上下文上限) + 4个虚拟设备
· 测试环境：真我 GT6 (16GB 物理内存 + 12GB 虚拟内存扩展)

测试数据报告：

1. 4B 模型极速压测：前置上下文约 1300 Token，单次连续生成 5229 个 Token（总负载达 6596 Token），速度稳在 10.69 t/s。Prefill（提示词读取）速度高达恐怖的 993 tokens/s。
2. 7B 模型极限满载：在 2360 Token 的前置上下文下，模型连续生成 4070 个 Token。总 Token 数精准撞线 8191 个，触发截断保护（truncated = 1），此时生成速度依然稳在 5.50 t/s，全程无 OOM 闪退。

· ⚠️ 散热警告：拉满 4 个虚拟设备及全量 NPU 会榨干芯片算力。实测长时间满血输出会导致手机严重发热并触发过热降频。强烈建议高强度使用时开启旁路供电并搭配物理散热背夹。

---

📦 包含内容

· llama-server 和 llama-cli 预编译二进制文件。
· 理论支持的高通 NPU 固件：libggml-htp-v73.so (8 Gen 2)、v75.so (8 Gen 3)、v79/v81.so (8 Elite 等)。(注：本项目仅在骁龙 8 Gen 3 (v75) 实机通过验证，其他架构理论上兼容，但可能受限于各家 OEM 的 SELinux 限制)
· 底层 FastRPC 驱动库：libcdsprpc.so、libvmmem.so、vendor.qti.hardware.dsp@1.0.so 等。

---

🚀 快速开始

1. 准备模型
必须使用 Q4_0 量化格式的 GGUF 模型。其他格式（如 Q4_K_M）无法被 NPU 后端识别，会报错闪退。

2. 权限绕过与固件注入 (极其重要)
由于 Android SELinux 策略的严格限制，非 Root 环境下 DSP 拒绝从 App 私有目录加载固件。你必须获取 Shell 权限，将固件复制到系统公共目录。

· 获取 Shell 权限：可通过激活 Shizuku 等工具获取底层 Shell 权限。
· 注入固件：利用获得权限的终端或文件管理器（例如开启 Shizuku 授权的 MT 管理器，或其他类似工具），将 my_npu_app/lib/ 目录下的所有 .so 文件，复制到系统的 /data/local/tmp/ 目录中。
  (如跳过此步，100% 报错 0x80000406)

3. 启动服务
解压包体，在 Termux 中执行：

4. 连接前端
启动成功后，可使用 SillyTavern (酒馆) 或 Chatbox 等第三方客户端，连接 API 接口：http://127.0.0.1:9932/v1。请务必在客户端中将 Context Size 设置为 8192。

---

⚠️ 避坑指南 (FAQ)

· 为什么一定要在电脑上交叉编译？ 因为 NPU 固件需要高通的 Hexagon SDK 工具链。不过你不需要自己编，直接用本仓库的包即可。
· 关于 --no-host：Termux 无法正确获取 NPU 内存映射，不加此参数会导致 fastrpc_mmap failed 崩溃。
· 关于上下文参数的“虚假繁荣”：实测发现，启动时设置 -c 16384 也能成功跑起来。但这只是因为系统采用了“懒分配”。一旦真实负载逼近 8000 Token，物理内存就会面临极大压力。为保证绝对稳定，日常使用请以 8192 作为上限。
· 硬件内存要求：若设备物理内存低于 12GB，强烈建议在系统中开启“内存扩展（虚拟内存）”，否则跑 7B 模型极易因 OOM 被系统强杀。
· 关于系统兼容性：即便获取了 Shell 权限，各家 OEM 的底层限制依然存在。若在部分严格系统上遇到 Permission denied，可能意味着该系统彻底封死了此路径。

---

Created with extreme perseverance. Enjoy the NPU speed!

---

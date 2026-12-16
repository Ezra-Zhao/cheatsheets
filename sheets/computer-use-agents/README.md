# 桌面 computer-use 智能体速查表：会看屏幕、会动手的 AI，先看这一页再装

2026 年 12 月 14 日，OpenAI 发布 Skydive：ChatGPT 能看着你的 Mac 屏幕，听你说话，替你点鼠标、打字、切应用。两天之内，开源平替一个接一个冒出来。名字都很响，权限都要得很大——屏幕录制、辅助功能、输入监控，等于把整台电脑交给一个模型。

这一页把目前主流的桌面 computer-use / 语音屏幕智能体放在一张表里比清楚：谁开源、能用哪个模型、要多少钱、要什么权限。再附一份上手命令和一份权限安全清单。先看表，再决定装哪个；先读安全清单，再决定装在哪台机器上。

完整速查（上手命令＋安全清单＋选型）：[CHEATSHEET.md](CHEATSHEET.md) · English: [README.en.md](README.en.md)

## 对比表

| 工具 | GitHub ★ | 开源 / 许可证 | 模型 | 平台 | 价格 | 上手方式 | 权限要求 | 备注 |
|---|---|---|---|---|---|---|---|---|
| OpenAI Skydive | 闭源 | 不开源，ChatGPT 的一个模式 | OpenAI 自家（GPT-6.1 Terra） | macOS（Windows 官方说随后到） | ChatGPT Pro $100/$200/$500 每月，或 Business Premium 席位；Free/Plus 用不了 | 更新 ChatGPT Mac 应用，点左下角 Skydive 图标 | 屏幕录制＋辅助功能；语音另需麦克风 | 2026-12-14 发布。屏幕画面走 OpenAI 云端；官方称不保存屏幕图像和录音 |
| Freefall | 17,079 | 开源，MIT | 任意：OpenAI / Anthropic / Gemini / OpenRouter / 本地模型 | macOS 为主；Windows、Linux 为预览版 | 免费，自己付模型 API 的钱；本地模型不花钱 | 下载 DMG，或一行脚本安装；也有源码构建 | 屏幕录制＋辅助功能＋输入监控＋麦克风 | Skydive 发布次日凌晨上线。应用未签名，首次打开要在系统设置里手动放行。作者自述用 Skydive 反向研究、约 30 分钟做出初版——此说法未独立验证 |
| OpenSky | 2,418 | 开源，MIT | ChatGPT 或 Gemini Live；离线可用 Ollama＋Whisper | macOS / Windows / Linux | 免费，自己付模型 API 的钱；离线模式不花钱 | 下载安装包（dmg / exe / AppImage） | 屏幕录制＋辅助功能；语音另需麦克风 | Mac 版已签名并通过苹果公证，Windows 版已签名。不填 key 也能先试两条本地命令 |
| DeskDive | 884 | 开源，Apache-2.0 | DeepSeek / Gemini Live / Ollama / 任意模型 | Linux / Windows / macOS | 免费，自己付模型 API 的钱 | 一行脚本装二进制，或 cargo 从源码装；自带 doctor 自检命令 | 看屏＋模拟键鼠，按系统授权；Wayland 原生模式目前只能看、不能动手 | Rust 写的，单个二进制约 16 MB。带 stdio MCP 接口，能挂到其他 agent 里当手用 |
| UI-TARS Desktop | 39,604 | 开源，Apache-2.0 | UI-TARS 等视觉模型，经各家 API 接入 | macOS / Windows / 浏览器 | 免费，自己付模型 API 的钱 | 装桌面应用，或 npm 装 Agent TARS 命令行 | 在 macOS 上需辅助功能等系统授权 | 字节跳动出品。偏开发者和自动化场景，不是语音陪聊型 |
| Cua | 36,040 | 开源，MIT | 自带 agent 和模型，框架本身不限 | macOS / Windows / Linux（多在沙盒和虚拟机里跑） | 框架免费；官方云沙盒是商业服务，价格看官网 | pip 装 SDK，或用 Lume 起一台 macOS 虚拟机 | 权限关在虚拟机/沙盒里；装到宿主机驱动时才需要宿主机授权 | 定位是给开发者搭 computer-use 的地基：驱动、沙盒、评测，不是给小白点的应用 |
| Anthropic Computer Use 参考实现 | 22,717（整仓） | 开源，MIT（示例代码） | Claude（Anthropic API） | 跑在 Docker 容器里的虚拟桌面 | 代码免费，按 Anthropic API 用量付费 | clone quickstarts 仓，进 computer-use-demo 目录按其说明用 Docker 起 | 不碰宿主机桌面，权限只在容器内 | 官方参考实现，适合开发者先在隔离环境里弄明白这类 agent 怎么工作 |

> ★ 数为 2026-12-16 用 GitHub API 实查的快照，之后会变。Skydive 的 ★ 不适用（闭源产品）。Anthropic 一行的 ★ 是 anthropics/claude-quickstarts 整个仓的星数，computer-use-demo 是其中一个目录。

## 选型一句话

- 已经在付 ChatGPT Pro 的钱、只用 Mac、不想折腾：**Skydive**，官方出品，省事，代价是贵和画面出机。
- Mac 上想要免费平替、模型自己挑：**Freefall**，但先接受它未签名、权限全开，试机再装。
- 三个系统都用、或者在意签名和离线：**OpenSky**，已签名，能全离线跑。
- Linux 用户、喜欢命令行、想把桌面操控挂给自己的 agent：**DeskDive**。
- 做自动化和评测、要批量跑任务：**UI-TARS Desktop** 或 **Cua**，这是开发者的工具箱。
- 只是想先弄明白这类东西怎么运作、又不想拿真机冒险：**Anthropic 参考实现**，关在 Docker 里看它干活。

## 装之前先看这一段

这类工具要的权限是所有软件里最高的一档：它能看你整块屏幕，能替你敲键盘点鼠标。屏幕上出现过什么——聊天、文档、验证码、银行页面——模型就可能看到什么。最低限度的稳妥做法：

1. 第一次试，装在闲置机器或新建的系统账户里，别装主力机。
2. 能本地模型就先本地模型；非要用云端模型，先问清三件事：画面发去哪家、存不存、训不训。
3. 开着它的时候，把密码管理器、银行、聊天软件关掉或排除在截屏之外。
4. 未签名的应用多留个心：安装包对一遍官网给的校验和再打开。

完整的权限对照和安全清单在 [CHEATSHEET.md](CHEATSHEET.md) 里。

## 数据来源

对比表里的星数、许可证、上线时间均于 2026-12-16 用 GitHub API 逐仓实查；Skydive 的价格、平台与权限来自 OpenAI 官方发布与帮助中心（经 MacRumors 等报道交叉核对）；各开源工具的安装与权限说法按各自仓库的公开文档转述，未抄录原文。

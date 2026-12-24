# 📚 Cheatsheets · 速查表合集

[![Stars](https://img.shields.io/github/stars/Ezra-Zhao/cheatsheets?style=social)](https://github.com/Ezra-Zhao/cheatsheets/stargazers) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

**命令想不起来、官方文档又太长？** 107 张一页速查表全收在这一个仓里：不用在几十个仓之间跳，按你手头的任务就能找到那张表（见下方「按任务找表」）。

- **本仓有什么**：命令行核心 19 张 ＋ 工具与专题 14 张 ＋ 热门工具西/葡双语 74 张，共 107 张；完整索引在下方三组表里
- **怎么找**：按场景找 → 下方「按任务找表」；按表名找 → 下方完整索引；全文搜索 → [网页版](https://ezra-zhao.github.io/cheatsheet-pages/)
- **怎么投稿**：缺的那张还没有？照 [CONTRIBUTING.md](CONTRIBUTING.md) 补一张进来——维护者只审不写，模板在 [template/TEMPLATE.md](template/TEMPLATE.md)

质量口径：命令行核心系列（git、docker、grep、awk 等 19 张）的每条命令都实跑验证过才写进去；其余各表对照原项目官方文档逐条核实。命令行与专题组有中文版，热门工具组为西语/葡语版，英文版见各表「语言」列。

> 如果这些表帮你省下了查文档的时间，点一个 ⭐ 就好。我在公开挑战把这个账号的 star 从 5 做到 20,000，每周一在 [X](https://x.com/EzraZhao64144) 上报一次实数。

**English**: Can't remember the command, and the docs are a novel? All 107 one-page cheatsheets live in this one repo — find them by the job you're doing (task index below), or contribute the one that's missing (see CONTRIBUTING.md; the maintainer reviews, contributors write). The 19 core command-line sheets (git, docker, grep, awk, …) had every command run and verified before it went in; the rest were checked line by line against the upstream docs. See the language column in each table for English / Spanish / Portuguese editions.

## 🗂️ 按任务找表

同一个仓，两种找法：这里按「你正在干什么」分 12 组；按表名查的完整索引在再下方（命令行核心 / 工具与专题 / 热门工具三组表）。

### 🔧 故障排查时

- [curl](sheets/curl/) — 接口不通、下载失败时调 HTTP
- [tcpdump](sheets/tcpdump/) — 抓包看流量、过滤器定位网络问题
- [lsof](sheets/lsof/) — 查谁占了端口、文件与进程句柄
- [systemd](sheets/systemd/) — 服务起不来、查 journal 日志
- [journalctl](sheets/journalctl/) — 按单元、时间与优先级查系统日志
- [linux-devops](sheets/linux-devops/) — Linux 与 DevOps 排障合集
- [claude-bughunter](sheets/claude-bughunter/) — 让 Claude 帮你找 bug

### 🖥️ 日常运维

- [ssh](sheets/ssh/) — 远程登录、密钥、隧道与跳板机
- [tmux](sheets/tmux/) — 会话、窗格，断线不丢活
- [tar](sheets/tar/) — 打包、查看、解包与压缩
- [find-xargs](sheets/find-xargs/) — 按条件找文件并批量处理
- [terminal-superpowers](sheets/terminal-superpowers/) — 终端效率技巧合集
- [digup](sheets/digup/) — 忘了文件名，用一句话找文件

### 🔤 文本与数据处理

- [awk](sheets/awk/) — 按列切分、统计文本
- [grep](sheets/grep/) — 在文件里搜内容、看上下文
- [jq](sheets/jq/) — 处理 JSON：过滤与重组
- [regex](sheets/regex/) — 正则：语法、分组、断言与常用模式
- [sql](sheets/sql/) — 查询、联表、聚合与窗口函数

### ☁️ 容器与云

- [docker](sheets/docker/) — 容器 run、日志、卷与 Compose
- [kubectl](sheets/kubectl/) — K8s 资源查看、排障与上下文切换
- [nvke](sheets/nvke/) — 在自己的 GPU 机器上开托管式 K8s
- [aws-emulator](sheets/aws-emulator/) — aws-emulator 上手速查
- [floci](sheets/floci/) — 本地 AWS 模拟器 Floci

### 🛡️ 安全自查

- [ports](sheets/ports/) — 最先被敲的 12 个端口，每扇配一件真实事件
- [osint](sheets/osint/) — 开源情报（OSINT）工具与方法
- [ai-agent-security](sheets/ai-agent-security/) — AI Agent 安全要点清单
- [codex-security](sheets/codex-security/) — codex-security 上手速查
- [openshell](sheets/openshell/) — OpenShell 安全速查
- [pentagi](sheets/pentagi/) — 自主渗透测试（仅限授权环境）
- [security-audit](sheets/security-audit/) — security-audit 上手速查
- [ifixai](sheets/ifixai/) — agent 上线公开前先审一遍

### 💻 开发工具

- [git](sheets/git/) — 提交、分支、rebase 与 reflog 救急
- [vim](sheets/vim/) — 移动、编辑、宏与寄存器
- [typescript](sheets/typescript/) — 类型标注、泛型与常见模式
- [astryx](sheets/astryx/) — Meta 开源设计系统 Astryx
- [chrome-devtools-mcp](sheets/chrome-devtools-mcp/) — 用 MCP 驱动 Chrome DevTools 调试
- [e2e](sheets/e2e/) — e2e（TesterArmy）测试速查
- [craft-anything](sheets/craft-anything/) — 洁净室逆向与重建引擎
- [open-code-review](sheets/open-code-review/) — 阿里的 AI 代码审查工具 ocr
- [spec-kit](sheets/spec-kit/) — 规格驱动开发工具包 Spec Kit
- [worktrunk](sheets/worktrunk/) — worktrunk 上手速查

### 🤖 AI 与 Agent

- [agent-internet](sheets/agent-internet/) — AI Agent 联网能力速查
- [ai-coding](sheets/ai-coding/) — AI 编程助手速查
- [computer-use-agents](sheets/computer-use-agents/) — 桌面操控智能体选型与安全清单
- [prompt-arsenal](sheets/prompt-arsenal/) — 12 个场景的成套提示词
- [agent-desktop](sheets/agent-desktop/) — agent-desktop 上手速查
- [anatomy](sheets/anatomy/) — 把抽象概念造成实体机器来讲的 skill
- [auto-ontology](sheets/auto-ontology/) — NVIDIA 本体构建工具上手
- [caveman](sheets/caveman/) — 让编程 agent 省 token 的工具
- [cc-switch](sheets/cc-switch/) — CC Switch 上手速查
- [cli-anything](sheets/cli-anything/) — 把任何软件变成给 agent 用的 CLI
- [codebase-memory-mcp](sheets/codebase-memory-mcp/) — 给代码 agent 的记忆 MCP
- [context-mode](sheets/context-mode/) — 把工具原始输出挡在上下文之外的 MCP
- [cursor-plugins](sheets/cursor-plugins/) — Cursor 插件速查
- [dsh-free-model](sheets/dsh-free-model/) — 不用 API key 用前沿模型（DeepSeek Harness）
- [dsh-go](sheets/dsh-go/) — 把编程 agent 装进安卓手机
- [dsh-superagent](sheets/dsh-superagent/) — 给仓库配一个值班 agent
- [ffmpeg-skill](sheets/ffmpeg-skill/) — ffmpeg 的 agent skill 版
- [game-studios](sheets/game-studios/) — Claude Code Game Studios 上手
- [ha-mcp](sheets/ha-mcp/) — ha-mcp 上手速查
- [harness2](sheets/harness2/) — 让 agent 改写自己指令的框架（Google Research）
- [hindsight](sheets/hindsight/) — 会学习的 agent 记忆
- [impeccable](sheets/impeccable/) — 给编程 agent 的设计指令集
- [improve](sheets/improve/) — 贵模型审库写计划、便宜模型照着执行
- [lightpanda](sheets/lightpanda/) — 为 agent 与自动化而生的无头浏览器
- [litellm](sheets/litellm/) — 一个 endpoint 接 100+ 模型
- [local-ai](sheets/local-ai/) — 本地跑 AI 上手
- [mattpocock-skills](sheets/mattpocock-skills/) — 给编程 agent 的工程 skills
- [mika](sheets/mika/) — 住在安卓手机里的 agent
- [orca](sheets/orca/) — 多个编程 agent 并行跑的工作台
- [paperclip](sheets/paperclip/) — 管一家 agent 公司
- [plannotator](sheets/plannotator/) — 在浏览器里圈点批注 agent 的计划与 diff
- [ponytail](sheets/ponytail/) — 让 agent 先想后写的规则 skill
- [skillevaluator](sheets/skillevaluator/) — SkillEvaluator 上手速查
- [superpowers](sheets/superpowers/) — Superpowers 上手速查
- [t3code](sheets/t3code/) — 从手机遥控你电脑上的编程 agent
- [thinkrail](sheets/thinkrail/) — JetBrains 孵化的 agent IDE
- [unslop](sheets/unslop/) — 把界面里的「AI 味」逐项改掉

### 🎬 多媒体与内容创作

- [ffmpeg](sheets/ffmpeg/) — 转码、剪辑、抽帧与合并
- [ai-video-dubbing](sheets/ai-video-dubbing/) — AI 视频多语种配音流程
- [ai-voice](sheets/ai-voice/) — 本地语音与 AI 语音
- [vibevoice](sheets/vibevoice/) — VibeVoice 上手速查
- [hyperframes](sheets/hyperframes/) — HyperFrames 上手速查
- [ppt-master](sheets/ppt-master/) — PPT Master 上手速查
- [postiz](sheets/postiz/) — 社媒排期发布 Postiz
- [marketingskills](sheets/marketingskills/) — 给 agent 的 40+ 营销 skills
- [text-to-cad](sheets/text-to-cad/) — 让 agent 用文字画 CAD

### 🧰 桌面、效率与生活

- [adobe-free-alternatives](sheets/adobe-free-alternatives/) — Adobe 各软件的免费替代品对照
- [desubscribe](sheets/desubscribe/) — SaaS 免费/自托管替代品与退订入口
- [android-ad-cleaner](sheets/android-ad-cleaner/) — 去掉安卓系统广告
- [cleanyourtv](sheets/cleanyourtv/) — CleanYourTV 上手速查
- [diplay](sheets/diplay/) — 在车机安卓屏上用 CarPlay
- [helium](sheets/helium/) — 不盯着你的 Chromium 隐私浏览器
- [vorssaint](sheets/vorssaint/) — macOS 菜单栏全能小工具集
- [misterdownloadmanager](sheets/misterdownloadmanager/) — Mister Download Manager 上手速查
- [filee](sheets/filee/) — 拖一拖就转换文件格式
- [knowledge-work-plugins](sheets/knowledge-work-plugins/) — knowledge-work-plugins 上手速查
- [open-notebook](sheets/open-notebook/) — Open Notebook 上手速查
- [horizon](sheets/horizon/) — 自托管 AI 新闻雷达
- [tiny11](sheets/tiny11/) — 把 Windows 11 做轻

### 🎯 求职与面试

- [sre-datacenter-interview](sheets/sre-datacenter-interview/) — SRE / 数据中心面试要点
- [ai-job-search](sheets/ai-job-search/) — 在自己机器上跑的 AI 求职工具

### 📖 学习与教育

- [openmaic](sheets/openmaic/) — 几分钟生成一间 AI 教室（清华 MAIC）
- [word-atlas](sheets/word-atlas/) — IELTS 词汇：一词一图
- [supervisor-skills](sheets/supervisor-skills/) — 给博士生的 AI 副导师

### 📈 金融与投资

- [daily-stock-analysis](sheets/daily-stock-analysis/) — daily_stock_analysis 上手速查
- [kronos](sheets/kronos/) — 金融 K 线基础模型 Kronos（信号先回测再谈）

## 命令行核心（19）

| 速查表 | 说明 | 语言 | 单仓 |
|---|---|---|---|
| [awk](sheets/awk/) | 文本处理：模式、内置变量、函数与配方 | 中文 · EN · ES · PT | [单仓](https://github.com/Ezra-Zhao/awk-cheatsheet) |
| [curl](sheets/curl/) | HTTP 请求：参数、认证、调试与下载 | 中文 · EN · ES · PT | [单仓](https://github.com/Ezra-Zhao/curl-cheatsheet) |
| [docker](sheets/docker/) | 容器：run 参数、日志、卷、Compose 与清理 | 中文 · EN · ES · PT | [单仓](https://github.com/Ezra-Zhao/docker-cheatsheet) |
| [ffmpeg](sheets/ffmpeg/) | 音视频处理：转码、剪辑、抽帧与合并 | 中文 · EN · ES · PT | [单仓](https://github.com/Ezra-Zhao/ffmpeg-cheatsheet) |
| [find-xargs](sheets/find-xargs/) | 文件查找与批量执行：find 19 条 + xargs 11 条 | 中文 · EN · ES · PT | [单仓](https://github.com/Ezra-Zhao/find-xargs-cheatsheet) |
| [git](sheets/git/) | 版本控制：提交、分支、rebase 与 reflog 救急 | 中文 · EN · ES · PT | [单仓](https://github.com/Ezra-Zhao/git-cheatsheet) |
| [grep](sheets/grep/) | 文本搜索：模式、上下文输出与管道用法 | 中文 · EN · ES · PT | [单仓](https://github.com/Ezra-Zhao/grep-cheatsheet) |
| [jq](sheets/jq/) | JSON 处理：过滤、重组与管道配方 | 中文 · EN · ES · PT | [单仓](https://github.com/Ezra-Zhao/jq-cheatsheet) |
| [journalctl](sheets/journalctl/) | 系统日志：按单元、启动、时间与优先级过滤，脚本化输出格式 | 中文 · EN · ES · PT | [单仓](https://github.com/Ezra-Zhao/journalctl-cheatsheet) |
| [kubectl](sheets/kubectl/) | Kubernetes：资源查看、排障与上下文切换 | 中文 · EN · ES · PT | [单仓](https://github.com/Ezra-Zhao/kubectl-cheatsheet) |
| [lsof](sheets/lsof/) | 查谁占用：端口、文件与进程句柄 | 中文 · EN · ES · PT | [单仓](https://github.com/Ezra-Zhao/lsof-cheatsheet) |
| [regex](sheets/regex/) | 正则表达式：语法、分组、断言与常用模式 | 中文 · EN · ES · PT | [单仓](https://github.com/Ezra-Zhao/regex-cheatsheet) |
| [sql](sheets/sql/) | SQL：查询、联表、聚合与窗口函数 | 中文 · EN · ES · PT | [单仓](https://github.com/Ezra-Zhao/sql-cheatsheet) |
| [ssh](sheets/ssh/) | 远程登录：密钥、隧道、跳板与配置 | 中文 · EN · ES · PT | [单仓](https://github.com/Ezra-Zhao/ssh-cheatsheet) |
| [systemd](sheets/systemd/) | 服务管理：unit、journalctl 与开机自启 | 中文 · EN · ES · PT | [单仓](https://github.com/Ezra-Zhao/systemd-cheatsheet) |
| [tar](sheets/tar/) | 归档打包：创建、查看、解包与压缩 | 中文 · EN · ES · PT | [单仓](https://github.com/Ezra-Zhao/tar-cheatsheet) |
| [tcpdump](sheets/tcpdump/) | 抓包过滤：网卡、主机/端口/协议过滤与抓包文件的写、读、轮转 | 中文 · EN · ES · PT | [单仓](https://github.com/Ezra-Zhao/tcpdump-cheatsheet) |
| [tmux](sheets/tmux/) | 终端复用：会话、窗格与快捷键 | 中文 · EN · ES · PT | [单仓](https://github.com/Ezra-Zhao/tmux-cheatsheet) |
| [vim](sheets/vim/) | 编辑器：移动、编辑、宏与寄存器 | 中文 · EN · ES · PT | [单仓](https://github.com/Ezra-Zhao/vim-cheatsheet) |

## 工具与专题（14）

| 速查表 | 说明 | 语言 | 单仓 |
|---|---|---|---|
| [adobe-free-alternatives](sheets/adobe-free-alternatives/) | Adobe 各软件的免费替代品对照 | 中文 · EN · ES · PT | [单仓](https://github.com/Ezra-Zhao/adobe-free-alternatives-cheatsheet) |
| [agent-internet](sheets/agent-internet/) | AI Agent 联网能力速查 | 中文 · ES · PT | [单仓](https://github.com/Ezra-Zhao/agent-internet-cheatsheet) |
| [ai-agent-security](sheets/ai-agent-security/) | AI Agent 安全要点速查 | 中文 · ES · PT | [单仓](https://github.com/Ezra-Zhao/ai-agent-security-cheatsheet) |
| [ai-coding](sheets/ai-coding/) | AI 编程工具与用法速查 | 中文 · ES · PT | [单仓](https://github.com/Ezra-Zhao/ai-coding-cheatsheet) |
| [ai-video-dubbing](sheets/ai-video-dubbing/) | AI 视频配音流程速查 | 中文 · EN · ES · PT | [单仓](https://github.com/Ezra-Zhao/ai-video-dubbing-cheatsheet) |
| [computer-use-agents](sheets/computer-use-agents/) | 桌面操控智能体选型：Skydive 与开源平替对比、上手与安全清单 | 中文 · EN | [单仓](https://github.com/Ezra-Zhao/computer-use-agents-cheatsheet) |
| [desubscribe](sheets/desubscribe/) | 退订与取消订阅入口速查 | 中文 · EN · ES · PT | [单仓](https://github.com/Ezra-Zhao/desubscribe-cheatsheet) |
| [linux-devops](sheets/linux-devops/) | Linux 与 DevOps 常用操作速查 | 中文 · ES · PT | [单仓](https://github.com/Ezra-Zhao/linux-devops-cheatsheet) |
| [osint](sheets/osint/) | 开源情报（OSINT）工具与方法速查 | 中文 | [单仓](https://github.com/Ezra-Zhao/osint-cheatsheet) |
| [ports](sheets/ports/) | 端口速查：最先被敲的 12 扇门，每扇配一件真实事件 | 中文 · EN | [单仓](https://github.com/Ezra-Zhao/ports-cheatsheet) |
| [prompt-arsenal](sheets/prompt-arsenal/) | 提示词武器库：12 个场景的成套提示词 | 中文 · ES · PT | [单仓](https://github.com/Ezra-Zhao/prompt-arsenal-cheatsheet) |
| [sre-datacenter-interview](sheets/sre-datacenter-interview/) | SRE / 数据中心面试要点速查 | 中文 · ES · PT | [单仓](https://github.com/Ezra-Zhao/sre-datacenter-interview-cheatsheet) |
| [terminal-superpowers](sheets/terminal-superpowers/) | 终端效率技巧合集 | 中文 · EN · ES · PT | [单仓](https://github.com/Ezra-Zhao/terminal-superpowers-cheatsheet) |
| [typescript](sheets/typescript/) | 类型系统：标注、泛型与常见模式 | 中文 · EN · ES · PT | [单仓](https://github.com/Ezra-Zhao/typescript-cheatsheet) |

## 热门工具速查 · 西语/葡语（74）

这一组是近几个月热门开源工具的上手速查表，西班牙语与葡萄牙语双语版，每张都链回原项目。

| 速查表 | 说明 | 语言 | 单仓 |
|---|---|---|---|
| [agent-desktop](sheets/agent-desktop/) | agent-desktop 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/agent-desktop-cheatsheet-es-pt) |
| [ai-job-search](sheets/ai-job-search/) | ai-job-search 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/ai-job-search-cheatsheet-es-pt) |
| [ai-voice](sheets/ai-voice/) | ai-voice 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/ai-voice-cheatsheet-es-pt) |
| [anatomy](sheets/anatomy/) | anatomy 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/anatomy-cheatsheet-es-pt) |
| [android-ad-cleaner](sheets/android-ad-cleaner/) | android-ad-cleaner 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/android-ad-cleaner-cheatsheet-es-pt) |
| [astryx](sheets/astryx/) | astryx 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/astryx-cheatsheet-es-pt) |
| [auto-ontology](sheets/auto-ontology/) | auto-ontology 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/auto-ontology-cheatsheet-es-pt) |
| [aws-emulator](sheets/aws-emulator/) | aws-emulator 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/aws-emulator-cheatsheet-es-pt) |
| [caveman](sheets/caveman/) | caveman 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/caveman-cheatsheet-es-pt) |
| [cc-switch](sheets/cc-switch/) | cc-switch 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/cc-switch-cheatsheet-es-pt) |
| [chrome-devtools-mcp](sheets/chrome-devtools-mcp/) | chrome-devtools-mcp 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/chrome-devtools-mcp-cheatsheet-es-pt) |
| [claude-bughunter](sheets/claude-bughunter/) | claude-bughunter 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/claude-bughunter-cheatsheet-es-pt) |
| [cleanyourtv](sheets/cleanyourtv/) | cleanyourtv 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/cleanyourtv-cheatsheet-es-pt) |
| [cli-anything](sheets/cli-anything/) | cli-anything 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/cli-anything-cheatsheet-es-pt) |
| [codebase-memory-mcp](sheets/codebase-memory-mcp/) | codebase-memory-mcp 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/codebase-memory-mcp-cheatsheet-es-pt) |
| [codex-security](sheets/codex-security/) | codex-security 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/codex-security-cheatsheet-es-pt) |
| [context-mode](sheets/context-mode/) | context-mode 上手速查 | 西/葡 · EN | [单仓](https://github.com/Ezra-Zhao/context-mode-cheatsheet-es-pt) |
| [craft-anything](sheets/craft-anything/) | craft-anything 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/craft-anything-cheatsheet-es-pt) |
| [cursor-plugins](sheets/cursor-plugins/) | cursor-plugins 上手速查 | 西/葡 · EN | [单仓](https://github.com/Ezra-Zhao/cursor-plugins-cheatsheet-es-pt) |
| [daily-stock-analysis](sheets/daily-stock-analysis/) | daily-stock-analysis 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/daily-stock-analysis-cheatsheet-es-pt) |
| [digup](sheets/digup/) | digup 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/digup-cheatsheet-es-pt) |
| [diplay](sheets/diplay/) | diplay 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/diplay-cheatsheet-es-pt) |
| [dsh-free-model](sheets/dsh-free-model/) | dsh-free-model 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/dsh-free-model-cheatsheet-es-pt) |
| [dsh-go](sheets/dsh-go/) | dsh-go 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/dsh-go-cheatsheet-es-pt) |
| [dsh-superagent](sheets/dsh-superagent/) | dsh-superagent 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/dsh-superagent-cheatsheet-es-pt) |
| [e2e](sheets/e2e/) | e2e 上手速查 | 西/葡 · EN | [单仓](https://github.com/Ezra-Zhao/e2e-cheatsheet-es-pt) |
| [ffmpeg-skill](sheets/ffmpeg-skill/) | ffmpeg-skill 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/ffmpeg-skill-cheatsheet-es-pt) |
| [filee](sheets/filee/) | filee 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/filee-cheatsheet-es-pt) |
| [floci](sheets/floci/) | floci 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/floci-cheatsheet-es-pt) |
| [game-studios](sheets/game-studios/) | game-studios 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/game-studios-cheatsheet-es-pt) |
| [ha-mcp](sheets/ha-mcp/) | ha-mcp 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/ha-mcp-cheatsheet-es-pt) |
| [harness2](sheets/harness2/) | harness2 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/harness2-cheatsheet-es-pt) |
| [helium](sheets/helium/) | helium 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/helium-cheatsheet-es-pt) |
| [hindsight](sheets/hindsight/) | hindsight 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/hindsight-cheatsheet-es-pt) |
| [horizon](sheets/horizon/) | horizon 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/horizon-cheatsheet-es-pt) |
| [hyperframes](sheets/hyperframes/) | hyperframes 上手速查 | 西/葡 · EN | [单仓](https://github.com/Ezra-Zhao/hyperframes-cheatsheet-es-pt) |
| [ifixai](sheets/ifixai/) | ifixai 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/ifixai-cheatsheet-es-pt) |
| [impeccable](sheets/impeccable/) | impeccable 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/impeccable-cheatsheet-es-pt) |
| [improve](sheets/improve/) | improve 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/improve-cheatsheet-es-pt) |
| [knowledge-work-plugins](sheets/knowledge-work-plugins/) | knowledge-work-plugins 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/knowledge-work-plugins-cheatsheet-es-pt) |
| [kronos](sheets/kronos/) | kronos 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/kronos-cheatsheet-es-pt) |
| [lightpanda](sheets/lightpanda/) | lightpanda 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/lightpanda-cheatsheet-es-pt) |
| [litellm](sheets/litellm/) | litellm 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/litellm-cheatsheet-es-pt) |
| [local-ai](sheets/local-ai/) | local-ai 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/local-ai-cheatsheet-es-pt) |
| [marketingskills](sheets/marketingskills/) | marketingskills 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/marketingskills-cheatsheet-es-pt) |
| [mattpocock-skills](sheets/mattpocock-skills/) | mattpocock-skills 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/mattpocock-skills-cheatsheet-es-pt) |
| [mika](sheets/mika/) | mika 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/mika-cheatsheet-es-pt) |
| [misterdownloadmanager](sheets/misterdownloadmanager/) | misterdownloadmanager 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/misterdownloadmanager-cheatsheet-es-pt) |
| [nvke](sheets/nvke/) | nvke 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/nvke-cheatsheet-es-pt) |
| [open-code-review](sheets/open-code-review/) | open-code-review 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/open-code-review-cheatsheet-es-pt) |
| [open-notebook](sheets/open-notebook/) | open-notebook 上手速查 | 西/葡 · EN | [单仓](https://github.com/Ezra-Zhao/open-notebook-cheatsheet-es-pt) |
| [openmaic](sheets/openmaic/) | openmaic 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/openmaic-cheatsheet-es-pt) |
| [openshell](sheets/openshell/) | openshell 上手速查 | 西/葡 · EN | [单仓](https://github.com/Ezra-Zhao/openshell-cheatsheet-es-pt) |
| [orca](sheets/orca/) | orca 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/orca-cheatsheet-es-pt) |
| [paperclip](sheets/paperclip/) | paperclip 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/paperclip-cheatsheet-es-pt) |
| [pentagi](sheets/pentagi/) | pentagi 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/pentagi-cheatsheet-es-pt) |
| [plannotator](sheets/plannotator/) | plannotator 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/plannotator-cheatsheet-es-pt) |
| [ponytail](sheets/ponytail/) | ponytail 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/ponytail-cheatsheet-es-pt) |
| [postiz](sheets/postiz/) | postiz 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/postiz-cheatsheet-es-pt) |
| [ppt-master](sheets/ppt-master/) | ppt-master 上手速查 | 西/葡 · EN | [单仓](https://github.com/Ezra-Zhao/ppt-master-cheatsheet-es-pt) |
| [security-audit](sheets/security-audit/) | security-audit 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/security-audit-cheatsheet-es-pt) |
| [skillevaluator](sheets/skillevaluator/) | skillevaluator 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/skillevaluator-cheatsheet-es-pt) |
| [spec-kit](sheets/spec-kit/) | spec-kit 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/spec-kit-cheatsheet-es-pt) |
| [superpowers](sheets/superpowers/) | superpowers 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/superpowers-cheatsheet-es-pt) |
| [supervisor-skills](sheets/supervisor-skills/) | supervisor-skills 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/supervisor-skills-cheatsheet-es-pt) |
| [t3code](sheets/t3code/) | t3code 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/t3code-cheatsheet-es-pt) |
| [text-to-cad](sheets/text-to-cad/) | text-to-cad 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/text-to-cad-cheatsheet-es-pt) |
| [thinkrail](sheets/thinkrail/) | thinkrail 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/thinkrail-cheatsheet-es-pt) |
| [tiny11](sheets/tiny11/) | tiny11 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/tiny11-cheatsheet-es-pt) |
| [unslop](sheets/unslop/) | unslop 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/unslop-cheatsheet-es-pt) |
| [vibevoice](sheets/vibevoice/) | vibevoice 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/vibevoice-cheatsheet-es-pt) |
| [vorssaint](sheets/vorssaint/) | vorssaint 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/vorssaint-cheatsheet-es-pt) |
| [word-atlas](sheets/word-atlas/) | word-atlas 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/word-atlas-cheatsheet-es-pt) |
| [worktrunk](sheets/worktrunk/) | worktrunk 上手速查 | 西/葡 | [单仓](https://github.com/Ezra-Zhao/worktrunk-cheatsheet-es-pt) |

## 相关项目

- [cheatsheet-skills](https://github.com/Ezra-Zhao/cheatsheet-skills)：核心速查表的 Agent Skills 版，可直接装进 Claude Code / Codex 等工具里用
- [bible-cuv-dataset](https://github.com/Ezra-Zhao/bible-cuv-dataset)：和合本圣经全量数据集（66 卷 / 1,189 章 / 31,103 节，JSONL，CC BY 4.0）
- [速查表网页版](https://ezra-zhao.github.io/cheatsheet-pages/)：全部速查表的可搜索网页版

每张表也保留了单仓（见各行「单仓」列），内容与本仓同步源一致；本仓是今后的主入口。

## 参与投稿

新表、补条目、纠错、补语言版本都欢迎，全部走 PR：维护者只审不写，内容由投稿者自备。格式、事实核查要求与审核流程见 [CONTRIBUTING.md](CONTRIBUTING.md)，起稿模板见 [template/TEMPLATE.md](template/TEMPLATE.md)。

## License

MIT © 2026 Guangyi Zhao

# tcpdump 命令速查表

[![GitHub](https://img.shields.io/badge/GitHub-Ezra--Zhao%2Ftcpdump--cheatsheet-blue?logo=github)](https://github.com/Ezra-Zhao/tcpdump-cheatsheet) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/Ezra-Zhao/tcpdump-cheatsheet/pulls)

觉得有用？点个 ⭐ 支持一下，也欢迎提 Issue 和 PR。

> 🌍 **语言 / Language**：**中文** · [English](CHEATSHEET.md) · [Español](README.es.md) · [Português](README.pt.md)

一页纸。三十条：选网卡、让名字解析别再骗你的 `-n`/`-nn`、主机/端口/网段过滤、协议过滤（包括 VLAN 那个坑）、用真正的逻辑组合过滤器、抓包文件的写与读与轮转，以及按你真正需要的深度读输出。没有口口相传的说法：每个过滤器与输出参数都**实跑验证**过——tcpdump 4.99.4 读取一份确定性 12 包夹具（ICMP、带 HTTP 载荷的 TCP、UDP 上的 DNS、ARP、NTP，外加一个 802.1Q VLAN 标签包），共 44 项断言。需要如实说明的是：验证沙箱的内核拒绝了实时抓包（`Operation not permitted`，无 CAP_NET_RAW），所以 3 条实时抓包条目按 `-h` 与 man 手册核对语法，并在表内明示；其余全部经 `-r` 逐包实证。本机实测与常见说法不一致的地方（裸 `tcp` 看不见 VLAN 标签内部、`host`/`net` 连 ARP 一起匹配、`-C` 的大小只收整数个百万字节），表里如实写明。

官方文档：https://www.tcpdump.org/manpages/tcpdump.1.html

## 面向谁

- 线上排障时抓了包、却被满屏解析名和无关流量淹没的人
- 写抓包脚本的人：过滤器为什么计数不对、轮转文件为什么不按预期切、退出前怎么只抓 N 个包
- 被 VLAN 环境坑过的人：包明明在文件里，`tcp` 却一条都不匹配
- 需要留证据的人：`-w` 存原始包、事后用 `-r` 换个过滤器反复审问同一份证据

## 怎么用

- **打印出来贴墙上**——就一页，排版就是为打印设计的。
- **存手机里**，线上抓包时掏出来对着敲。
- **当索引用**——三十条覆盖 tcpdump 的日常工作集：入门 5 条、主机与端口过滤 6 条、协议过滤 5 条、逻辑组合 4 条、抓包文件 5 条、读输出 5 条。

## 先跑起来（30 秒）

```bash
tcpdump --version              # 先确认版本（本表实测环境：tcpdump 4.99.4）
sudo tcpdump -D                # 列出能抓的网卡
sudo tcpdump -i eth0 -nn -c 20 'tcp port 443'   # 只抓 20 个包，数字显示，不解析名
```

## 黄金组合

```bash
sudo tcpdump -i eth0 -nn -w incident.pcap 'host 203.0.113.80'  # 先把证据存下来
tcpdump -nn -r incident.pcap 'tcp'    # 事后离线慢慢审——过滤器可以反复换
```

## 收录了什么

| 分区 | 条数 | 内容 |
|---|---|---|
| 🚀 入门 | 5 | -D 列网卡、-i 单网卡抓包、-i any 全网卡、-n 不解析主机名、-nn 连端口名也不解析 |
| 🎯 主机与端口过滤 | 6 | host、src/dst host、net 网段、port、src/dst port、portrange |
| 🔬 协议过滤 | 5 | tcp、udp、icmp、arp、vlan（及其位移效应） |
| 🧩 逻辑组合 | 4 | and、or、not、括号与 ether host |
| 💾 抓包文件 | 5 | -w 写、-r 读、-c 计数、-C/-W 按大小轮转、-G 按时间轮转 |
| 🔍 读输出 | 5 | -v/-vv/-vvv 详细度、-X 十六进制、-A ASCII 载荷、-e 与 -tttt、-s 抓取长度与 -l |
| **合计** | **30** | |

## 为什么是这 30 条

1. **裸 `tcp` 看不见 VLAN 标签里面。** 夹具里有 6 个 TCP 包，`tcp` 只匹配 5 个——带 802.1Q 标签的那个必须写 `vlan and tcp`，且 `vlan` 必须排在前面，它会移动其后所有原语的匹配位置。这是抓包计数对不上时最隐蔽的原因之一。
2. **`host` 和 `net` 连 ARP 一起匹配。** `host 192.168.1.1` 在夹具里是 3 个包不是 2 个——ARP 的 who-has 也算。不知道这条，过滤计数永远差一个，还查不出为什么。
3. **不加 `-nn`，脚本就别想 grep。** 端口 80 会被写成 `.http`、53 写成 `.domain`，你按数字写的匹配全落空。名字解析还会自己产生 DNS 流量污染抓包。
4. **`-C` 的单位是百万字节、且这版只收整数。** 实测 `-C 0.001` 直接报 `invalid file size`；轮转文件名是 `cap.pcap0` 这种裸数字后缀，没有点。写轮转脚本前先看这一条。

## 欢迎 PR

发现错误，或者有值得补的条目？欢迎开 Issue 或 PR。提交命令前请务必真的运行一遍，并注明你的 `tcpdump --version` 版本——本表只收录实跑过的命令，没实跑的会明说。

## 更多速查表（同一作者）

- [TypeScript 速查表](https://github.com/Ezra-Zhao/typescript-cheatsheet) — 70 项编译断言全过
- [tar 速查表](https://github.com/Ezra-Zhao/tar-cheatsheet) — 63 项断言全过
- [lsof 速查表](https://github.com/Ezra-Zhao/lsof-cheatsheet) — 50 项断言全过
- [grep 速查表](https://github.com/Ezra-Zhao/grep-cheatsheet) — 57 项断言全过
- [awk 速查表](https://github.com/Ezra-Zhao/awk-cheatsheet) — 65 项断言全过
- [find + xargs 速查表](https://github.com/Ezra-Zhao/find-xargs-cheatsheet) — 65 项断言全过
- [systemd 速查表](https://github.com/Ezra-Zhao/systemd-cheatsheet) — 76 项断言全过
- [kubectl 速查表](https://github.com/Ezra-Zhao/kubectl-cheatsheet) — 75 项断言全过
- [tmux 速查表](https://github.com/Ezra-Zhao/tmux-cheatsheet) — 73 项断言全过
- [正则表达式速查表](https://github.com/Ezra-Zhao/regex-cheatsheet) — 100 项断言全过
- [jq 速查表](https://github.com/Ezra-Zhao/jq-cheatsheet) — 48 项断言全过
- [curl 速查表](https://github.com/Ezra-Zhao/curl-cheatsheet) — 46 项断言全过
- [Docker 速查表](https://github.com/Ezra-Zhao/docker-cheatsheet) — 44 项断言全过
- [ffmpeg 速查表](https://github.com/Ezra-Zhao/ffmpeg-cheatsheet) — 37 项断言全过
- [Git 速查表](https://github.com/Ezra-Zhao/git-cheatsheet) — 30 项断言全过
- [SQL 速查表](https://github.com/Ezra-Zhao/sql-cheatsheet) — 30 项断言全过
- [SSH 速查表](https://github.com/Ezra-Zhao/ssh-cheatsheet) — 26 项断言全过
- [Vim 速查表](https://github.com/Ezra-Zhao/vim-cheatsheet) — 22 项断言全过

## License

MIT © 2026 Guangyi Zhao

---

📬 讨论与新表预告：Telegram [t.me/EzraZhao777](https://t.me/EzraZhao777)（新表发布、勘误与选题投票都在这里）

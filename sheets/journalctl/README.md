# journalctl 命令速查表

[![GitHub](https://img.shields.io/badge/GitHub-Ezra--Zhao%2Fjournalctl--cheatsheet-blue?logo=github)](https://github.com/Ezra-Zhao/journalctl-cheatsheet) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/Ezra-Zhao/journalctl-cheatsheet/pulls)

觉得有用？点个 ⭐ 支持一下，也欢迎提 Issue 和 PR。

> 🌍 **语言 / Language**：**中文** · [English](CHEATSHEET.md) · [Español](README.es.md) · [Português](README.pt.md)

一页纸。三十条：按你真正需要的顺序读日志、启动与时间窗口、按单元/优先级/模式/原始字段过滤、让 journalctl 变成脚本工具的输出格式，以及维护命令——包括两条我们**故意没有执行**的。没有口口相传的说法：36 项断言全部在本机**真实日志上实跑**（systemd 255），方法是用 `logger` 与 `systemd-cat` 在唯一标签下种入探针消息，内容、优先级、来源都预先知道，再逐条过滤核对。实测纠正了常见印象的地方（本机日志里只有一个启动、没有归档文件；`--verify` 对正在写入的活动文件会报损坏），表里如实写明；`--vacuum-*`、`--rotate`、`--flush` 会删数据或改状态，只按 `--help` 与 man 手册核对、未执行，表内逐条标注。

官方文档：https://www.freedesktop.org/software/systemd/man/latest/journalctl.html

## 面向谁

- 在 journalctl 里翻了半天 pager 还没找到刚才那条报错的人
- 写监控/排障脚本的人：怎样让输出能被机器比对、过滤为空到底是没日志还是写错了标签
- 运维多台机器的人：上一启动的日志还在不在、日志占了多少盘、怎么把死系统的日志挂过来读
- 被「No entries」骗过的人：拼错单元名/标签名不报错、只给空结果

## 怎么用

- **打印出来贴墙上**——就一页，排版就是为打印设计的。
- **存手机里**，线上排障时掏出来对着敲。
- **当索引用**——三十条覆盖 journalctl 的日常工作集：读日志 6 条、启动与时间 5 条、过滤 7 条、输出格式 6 条、维护与日志文件 6 条。

## 先跑起来（30 秒）

```bash
journalctl --version                    # 先确认版本（本表实测环境：systemd 255）
journalctl -b -p err --no-pager         # 本次启动以来的错误及以上
journalctl -u ssh.service -f            # 盯住一个服务的新日志
```

## 黄金组合

```bash
journalctl --no-pager -u <服务> --since "1 hour ago" -p warning   # 事故三件套：单元 × 时间窗 × 优先级
```

## 收录了什么

| 分区 | 条数 | 内容 |
|---|---|---|
| 📖 读日志 | 6 | 全量与 --no-pager、-n 行数、-f 跟随、-r 倒序、-e 跳到结尾、-k 内核消息 |
| 🕐 启动与时间 | 5 | -b 本次启动、--list-boots 与 -b -1、--since/--until、相对时间、时间窗×单元配方 |
| 🎯 过滤 | 7 | -u 单元、多 -u、-p 级别、-p 区间、-g 正则、-t 标签、原始字段匹配 |
| 🖨️ 输出格式 | 6 | -o cat、-o json/json-pretty、-o verbose、short-iso/short-full、-o export、--output-fields 与 -x |
| 🧹 维护与日志文件 | 6 | --disk-usage、--vacuum（未执行）、--verify、--file/--directory、--header、--sync |
| **合计** | **30** | |

## 为什么是这 30 条

1. **空结果不等于没日志。** 单元名或标签拼错，journalctl 不报错、只回 `-- No entries --`（实测）。先用已知存在的标签验证你的命令形态，再下结论。
2. **`-p err` 是上限不是单级。** 它表示 err 及更严重（0–3 级）。探针实测：err/warning/info 三条里只有 err 被留下；想要带状区间得写 `-p warning..err`，方向写反又是静默空结果。
3. **上一启动的日志可能根本不在。** 本机 `--list-boots` 只有一个启动，`-b -1` 直接报错退出 1——易失存储或轮转吃掉了旧启动时，谁也变不出日志。承诺调旧日志前先查这一条。
4. **`--verify` 只验归档文件。** 对正在写入的活动文件执行，实测报 `File corruption detected`——那是并发写入的假象，不是日志坏了。拿活动文件的结果去报修，只会误报。

## 欢迎 PR

发现错误，或者有值得补的条目？欢迎开 Issue 或 PR。提交命令前请务必真的运行一遍，并注明你的 `systemd --version` 版本——本表只收录实跑过的命令，没实跑的会明说。

## 更多速查表（同一作者）

- [tcpdump 速查表](https://github.com/Ezra-Zhao/tcpdump-cheatsheet) — 44 项断言全过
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

# 速查表模板 · Cheatsheet Template

投稿起稿用：复制本文件到 `sheets/<name>/README.md`（主版）与 `sheets/<name>/CHEATSHEET.md`（英文速查页），把 `<...>` 换成实测内容。投稿前先读 [CONTRIBUTING.md](../CONTRIBUTING.md) 的事实核查要求。

---

## README.md 主版骨架

```markdown
# <工具名> Cheatsheet — <一句话：这张表帮谁解决什么>

<上游项目链接（如有）：[owner/repo](https://github.com/owner/repo)（核查日期 YYYY-MM-DD）>

## 面向谁

<谁在什么场景下会打开这张表，1–2 句>

## 怎么用

<整张表 1 分钟看完的读法；先看哪节、救急时跳哪节>

## 收录了什么

<条目构成：共 N 条，按场景分 X 节>

## 为什么是这 N 条

<取舍标准：高频优先 / 官方文档覆盖 / 实跑踩过的坑>

## 欢迎 PR

补条目、纠错、补语言版本都欢迎，流程见 [CONTRIBUTING.md](../../CONTRIBUTING.md)。

## License

MIT
```

## CHEATSHEET.md 英文速查页骨架

```markdown
# <Tool> Cheatsheet — <one line: what this sheet proves/does>

## ⚙️ Setup

| Command | What it does |
|---|---|
| `<command>` | <shortest possible note> |

## 📅 Daily workflow

| Command | What it does |
|---|---|
| `<command>` | <note> |

## 🆘 Rescue kit

| Command | What it does |
|---|---|
| `<command>` | <note; mark destructive ones ⚠️> |
```

## 自查（提交前逐项过，与 PR 模板一致）

- [ ] 命令型条目已在本地实跑，环境与版本写进 PR
- [ ] 工具型条目已对照官方文档，上游链接与核查日期齐全
- [ ] 没有未核实的数字（星数、价格、版本、日期）
- [ ] 危险操作已显式标注
- [ ] 仓根 README 已加行：完整索引 ＋「按任务找表」
- [ ] LICENSE 文件已放入本表目录

# 投稿指南 · Contributing

这个仓的维护方式学 tldr：**维护者只审不写，内容由投稿者自备**。你补的那张表，会带着你的名字留在这个仓里。

三种投稿都欢迎：

1. **新增一张表**——仓里还没有的命令、工具或专题
2. **补条目 / 纠错**——给现有表加实跑过的条目，或指出错误（附正确依据）
3. **补语言版本**——给现有表加中文 / English / Español / Português 版本

## 目录结构

新表放在 `sheets/<name>/` 下，`<name>` 用小写连字符（如 `sheets/tcpdump/`）：

| 文件 | 要求 |
|---|---|
| `README.md` | 主版（中文或英文），结构照 [template/TEMPLATE.md](template/TEMPLATE.md) |
| `CHEATSHEET.md` | 英文速查页（命令型表必备；工具型专题可与 README 合并） |
| `README.es.md` / `README.pt.md` | 西语 / 葡语版（可选，有就更好） |
| `LICENSE` | MIT，照仓根目录 LICENSE 复制 |

同时在仓根 `README.md` 里加行：完整索引对应组别一行 ＋「按任务找表」对应分组一行。

## CHEATSHEET.md 规范

- **一页**：一张表只解决一个主题，条目以「够用」为准——核心命令表惯例约 30 条，宁缺毋滥
- 每条命令**可直接复制运行**，后面跟一句最短说明；占位符用 `<...>` 标明要替换的部分
- 按使用场景分小节（如 Setup / 日常 / 救急），不按字母序堆砌
- 危险操作（删除、覆盖、改权限类）必须显式标注风险

## 事实核查要求（硬门槛）

- **命令型条目必须本地实跑过**才提交，PR 里写明实跑环境（系统、工具版本）
- **工具型专题**对照原项目官方文档或官方仓逐条核实，表内注明上游链接与核查日期
- 数字（星数、价格、版本、日期）只写核查当天的实测值并标日期；**没核实的数字不许写**
- 经文、法规、标准类引用逐字引原文，转述要明说是转述

## 审核流程

1. 提交 PR（用 PR 模板的自查清单逐项过）
2. 维护者跑**独立交叉审**：换一个模型/通道复核事实准确性与表述，审出的问题在 PR 里逐条改
3. 审过合并；维护者把新表同步进索引、网页版与配套渠道
4. 被拒的常见原因：条目未实跑、数字无来源、把上游 README 整段搬运（要 clean-room 用自己的话重写）

## 署名与许可

- 全仓 MIT；投稿即表示同意你的内容以 MIT 发布
- 表内可保留作者署名行（「作者：你的名字」）；上游项目必须链回原仓并注明其原许可
- 不接受：带推广链接的投稿、未授权转载、虚构的用户评价或使用数据

---

**English summary**: Contributions welcome — new sheets, additions, corrections, translations. Maintainer reviews only; contributors bring the content. Command entries must be run locally before submission (state OS/tool version in the PR); tool sheets must be checked against upstream docs with a check date; unverified numbers are not accepted. Every PR passes an independent cross-review before merge. MIT licensed; keep upstream attribution and license notes.

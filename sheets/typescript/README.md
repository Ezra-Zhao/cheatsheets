# TypeScript 速查表

[![GitHub](https://img.shields.io/badge/GitHub-Ezra--Zhao%2Ftypescript--cheatsheet-blue?logo=github)](https://github.com/Ezra-Zhao/typescript-cheatsheet) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/Ezra-Zhao/typescript-cheatsheet/pulls)

觉得有用？点个 ⭐ 支持一下，也欢迎提 Issue 和 PR。

> 🌍 **语言 / Language**：**中文** · [English](CHEATSHEET.md) · [Español](README.es.md) · [Português](README.pt.md)

一页纸。三十条：该手写的标注与该交给推断的部分、把联合类型收窄到手边这一型的办法、泛型与类型代数（`keyof`、映射类型、条件类型与 `infer`、模板字面量类型）、工具类型，以及决定生成代码到底是被检查还是被轻信的信任边界（`unknown`、品牌类型、载荷守卫）。背景是 GitHub Octoverse 2025（2025-10-28 发布）：TypeScript 已在 2025 年 8 月成为 GitHub 上按贡献者数计的第一大语言——类型系统让 AI 辅助编程更可靠，正是它登顶的原因之一。本表的每条片段都经 `tsc --strict` **真实编译验证**（TypeScript 5.9.3），正文声称的类型逐个用类型恒等断言证明，注释里引用的报错都先复现过、带着真实错误码；编译器纠正了初稿的地方，表里如实写明。

官方文档：https://www.typescriptlang.org/docs/handbook/intro.html

## 面向谁

- 每天写 TS、但泛型和类型体操靠猜的人：`keyof`、索引访问、映射类型、条件类型在本表里都给最小可编译示例
- 让 AI 写代码、又怕它写出"能跑但类型是谎言"的人：`unknown` 边界、载荷守卫、品牌类型、`as` 的真实代价都在信任边界一节
- 被 tsc 报错淹没的人：最后一条专门拆解一条 TS2345 的读法——从右往左读，先看目标再看来源
- 从 JavaScript 迁过来的人：哪些标注值得写、哪些交给推断，`interface` 与 `type` 怎么分工

## 怎么用

- **打印出来贴墙上**——就一页，排版就是为打印设计的。
- **存手机里**，写代码卡壳时掏出来对着查。
- **当索引用**——三十条覆盖 TypeScript 的日常工作集：基础 7 条、收窄与穷尽 4 条、泛型与类型代数 6 条、运算符与工具类型 3 条、信任边界 4 条、类/模块/编译器 6 条。

## 先跑起来（30 秒）

```bash
npx tsc --version              # 先确认版本（本表实测环境：TypeScript 5.9.3）
npx tsc --strict --noEmit demo.ts   # 本表的验证方式：严格模式编译，过了才印
```

## 黄金组合

```ts
const raw: unknown = JSON.parse(text);   // 边界上先叫 unknown
if (isPayload(raw)) { /* 守卫里逐项验过，才当 Payload 用 */ }
```

## 收录了什么

| 分区 | 条数 | 内容 |
|---|---|---|
| 🧱 基础 | 7 | 标注与推断、数组/元组/readonly、对象可选与只读、interface 与 type、联合与交叉、字面量与 as const、enum 与常量对象 |
| 🧭 收窄与穷尽 | 4 | typeof/in/instanceof 收窄、可辨识联合、类型谓词与断言函数、never 穷尽检查 |
| 🏗️ 泛型与类型代数 | 6 | 泛型函数与约束、keyof 与 typeof、索引访问类型、映射类型、条件类型与 infer、模板字面量类型 |
| 🛠️ 运算符与工具类型 | 3 | satisfies、工具类型一（Partial/Pick/Omit 等）、工具类型二（ReturnType/Parameters/Awaited） |
| 🔐 信任边界 | 4 | unknown/any/never、品牌类型、JSON 载荷守卫、as 与 ! 的真实代价 |
| 📦 类、模块与编译器 | 6 | 类与参数属性、import type、声明文件、strict 两个关键开关、async 与 Promise 类型、读懂 tsc 报错 |
| **合计** | **30** | |

## 为什么是这 30 条

1. **类型是给检查器的合同，不是给人看的注释。** 本表每条声称的类型（如 `get("port")` 是 `number` 而不是联合）都用类型恒等断言证明过，不是"看起来应该是"。
2. **报错要先复现再引用。** 注释里每个 ✗ 后面的错误码（TS18046、TS2322、TS2345、TS2352 等）都来自一个最小复现文件的真实 tsc 输出；两个"对照组"同样重要：数字 enum 拒绝非成员字面量（`Color = 99` 报 TS2322）、却接受任何 `number` 类型的值；关掉 strict 后被拒的代码能过——都如实写明。
3. **AI 时代的分界线在数据边界上。** 类型在运行时会被擦除，`JSON.parse` 给的是 `any`；本表把"边界命名 unknown、逐项守卫、验证后才铸品牌类型"做成固定动作，而不是把 `as` 撒满代码库。
4. **穷尽检查让联合类型自己当清单。** 给联合加一个新成员，所有没处理它的 switch 会在 `never` 那一行报错——这是 TS 里最便宜的防漏机制，单独占一条。

## 欢迎 PR

发现错误，或者有值得补的条目？欢迎开 Issue 或 PR。提交片段前请务必用 `tsc --strict` 真编译一遍，并注明你的 `tsc --version`——本表只收录编译器接受过的代码（引用的报错除外，那些要附最小复现）。

## 更多速查表（同一作者）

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

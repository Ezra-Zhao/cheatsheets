# 第一次用 Astryx 演练 | First Astryx drill: install, theme, swizzle, agent

在一个小页面上把关键动作走一遍，先确认门槛，再动手：

1. **先查门槛**：确认项目能用 React 19+（`react` / `react-dom` 版本）。升不上去就停在这里，别硬装。
2. **装三件套**：`npm install @astryxdesign/core @astryxdesign/theme-neutral @stylexjs/stylex`，按原仓 core 包 README 的 Quick Start 做几行 CSS 导入 + 主题 Provider，先让一个现成组件（比如 Button）在页面上渲染出来。
3. **CLI 双装**：`npm install -D @astryxdesign/cli` 再 `npm i -g @astryxdesign/cli`；然后在 `package.json` 里加上原仓给的那条 `astryx` 脚本，用 `npm run astryx -- component --list` 验证能列出组件。
4. **换主题试水**：把主题换成另一个包（比如 matcha 或 gothic），刷新页面对比观感，再换回来。体会一次「主题即 CSS 变量覆盖」是什么意思。
5. **swizzle 一个组件**：挑一个你最可能改的组件，用 CLI 把它的源码弹进项目，改一处样式，确认改动归你所有、升级时心里有数。
6. **让 agent 上手**：在你的编程 agent 里让它用 Astryx 的组件搭一个小区块，看它是否会自己调 CLI 查文档。产出和你手写的风格是否一致——这一步就是 Astryx 现在最大的卖点，值得亲手验一次。

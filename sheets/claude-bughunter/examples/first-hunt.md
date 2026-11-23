# 第一次用 Claude-BugHunter 演练 | First Claude-BugHunter drill: scope first, hunt second

在一个你有授权的目标上把关键动作走一遍，先立范围，再开打：

1. **先写清授权**：动手前把授权依据落到字面——赏金计划名与范围页、渗透委托书、CTF 靶场或自家系统，四选一确认。说不清授权来源的，先停手，这套包的验证门就是为这一步设的。
2. **选装法**：只想先试水的走插件路——在 Claude Code 里跑 `/plugin marketplace add elementalsouls/Claude-BugHunter` 再 `/plugin install claude-bughunter@elementalsouls`；要 `hunt` 项目脚手架和 `cbh` 命令行的，走复制路 clone 后跑 `scripts/install.sh`。
3. **平常话开场**：打开 Claude Code，用一句平常话说清在测什么、在什么范围内，例如「在测 acme.com，一个在范围内的 HackerOne 目标，先做侦察并给攻击面排序」。对应的 recon 与方法论 skill 会自己加载，不用逐个点名。
4. **先侦察后排序**：让它先跑子域枚举与存活探测、做技术指纹，再按可打性给攻击面排序。排序靠前的入口（例如开了 introspection 的 GraphQL、OAuth 回调）再逐个往下走，不要一上来全网撒开。
5. **提交前过 7 问门**：每条发现提交前让 `triage-validation` 逐项过 7-Question Gate，重点确认两条——资产在范围内（Q3）、影响在计划接受清单上（Q2）。过不了门的发现宁可放下，不许硬提交。
6. **证据卫生收尾**：截图与记录先脱敏（cookie、受害者 PII 先处理掉）再归档；报告按目标平台的 VRT 口径定级，交付物放在项目文件夹里，不散落各处。

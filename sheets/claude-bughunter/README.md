# Claude-BugHunter 速查表 | Claude-BugHunter Cheatsheet | Guía rápida de Claude-BugHunter

**给 Claude Code 装一套赏金猎人方法论——但先看第一屏的授权卡：只测你拥有或有书面授权的资产，过不了 7 问验证门就不许提交**

> 一页看懂 elementalsouls/Claude-BugHunter：给 Claude Code 的漏洞赏金与外部红队技能包。83 件 skill 按主题自动加载，你用平常话说清在测什么，对应的 skill 自己挂上，不用逐个点名。素材来自 681 份已披露的 HackerOne 报告，其中 433 份逐条可引可查。这张不卖攻击口号，卖的是范围与验证门：授权边界先行、四层结构、两条装法先选哪条。

- 上游项目：[elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)（2026-11-17 实测 8,611 ★ / 1,306 forks，2 个 release；代码 MIT、内容 CC BY 4.0，根目录只有英文 README）
- 平台：Claude Code（完整功能）；同一套 SKILL.md 也可装 OpenCode、Codex CLI、Hermes、Antigravity（斜杠命令与 hunt 引擎只在 Claude Code）
- 本页结构：中文主文 → English → Español → Português
- 同系列：[codex-security 速查表](https://github.com/Ezra-Zhao/codex-security-cheatsheet-es-pt)是厂商出的扫描 CLI 加 SDK 加 CI，[security-audit 速查表](https://github.com/Ezra-Zhao/security-audit-cheatsheet-es-pt)是给 agent 用的审计方法论 skill；这张是赏金猎人社区蒸馏出的方法论包，三张分工不同、互引不抢读者

---

Apoyo y más: [GitHub Sponsors](https://github.com/sponsors/Ezra-Zhao) · [Gumroad — plantillas y cuadernos que uso](https://ezraflow28.gumroad.com) · [Ko-fi](https://ko-fi.com/ezra777zhao)

## 第一屏·授权卡（本张的命门，先定死再动手）

| 口径 | 实际情况（原仓自述） |
|---|---|
| 只测有授权的资产 | 只适用于你拥有或有书面授权评估的资产：赏金计划范围内的目标、渗透委托书、CTF 靶场、自家系统。指向未核实的第三方目标时，验证门会自动触发 |
| 提交前过 7 问门 | `triage-validation` 的 7-Question Gate 在提交前逐项问，其中专问两条：资产是否在范围内（Q3）、影响是否在计划接受清单上（Q2）。过不了门就不提交 |
| 明确排除的用途 | 未授权目标的 0-day 武器化、后渗透工具、恶意软件开发、大规模目标基础设施——原仓明示不做 |
| 模型自带安全闸 | Anthropic 的模型对漏洞利用类请求有实时防护，连已授权的在范围工作也可能被拒，这不是这套包的问题。做正经授权进攻工作的，走 Anthropic 免费的 Cyber Verification Program（CVP）申请调整；不要把进攻委托改写成防御口吻去绕分类器，原仓明示走申请这条路 |

## 四层结构卡

| 层 | 内容（原仓口径） |
|---|---|
| Think 想 | `bb-methodology` 加 `redteam-mindset`：五阶段非线性工作流、批判性思考框架、红队操作纪律 |
| Hunt 打 web 应用 | 58 件 `hunt-*` skill，素材来自 681 份已披露的 HackerOne 报告，按漏洞类组织：每类的检测模式、载荷、绕过表与链式模板 |
| Hit the perimeter 打边界 | 企业平台链：M365 与 Entra、Okta、vCenter、SSL-VPN 设备、SharePoint、云 IAM 等 2024–2026 CVE 链，加拿到凭据后的提权路径 |
| Ship it 交付 | `triage-validation` 加报告与 `evidence-hygiene`：7 问门、按 VRT 定级、范围外申诉话术、PII 脱敏、红队交付格式 |

83 件 skill 的构成（原仓目录）：hunt 类 58、企业平台攻击 10、报告与验证 6、侦察与 OSINT 5、方法论与心态 4；另带 15 条斜杠命令（`/hunt`、`/recon`、`/report` 等）与一个把目标攻击面映射好、再把每个发现路由到对应 skill 的 engagement 引擎。工作流是六阶段非线性：侦察 → 测绘与排序 → hunt → 验证 → 报告，范围在代码层强制执行。

## 两条装法，先选哪条

| 路 | 装法 | 多给什么、少给什么 |
|---|---|---|
| 插件路（原仓推荐） | 在 Claude Code 里跑 `/plugin marketplace add elementalsouls/Claude-BugHunter` 再 `/plugin install claude-bughunter@elementalsouls` | 83 件 skill 加 15 条命令，带 `claude-bughunter:` 命名空间、随插件版本自动更新，不往 `~/.claude/` 拷文件；`cbh` 命令行要另用 pipx 单独装；`hunt` 项目脚手架没有，只有复制路有 |
| 复制路 | `git clone https://github.com/elementalsouls/Claude-BugHunter.git` 后跑 `scripts/install.sh`（Windows 用 `scripts/install.ps1`） | skill 与命令拷进 `~/.claude/`；多给 `cbh` 命令行与 `hunt` engagement 脚手架（项目文件夹、状态与编排） |

数字口径如实标注：原仓标题处有一处写 82 skills，正文与目录写 83，以正文与目录的 83 为准。插件路想补 `cbh`：`pipx install git+https://github.com/elementalsouls/Claude-BugHunter`。

## 多家 harness 一行版

同一套 SKILL.md 可装五家：Claude Code、OpenCode、Codex CLI、Hermes Agent、Google AntiGravity，一条命令全装：`bash scripts/install.sh --all --burp-mcp`（Windows：`pwsh ./scripts/install.ps1 -All -BurpMcp`）。知识层五家通用；斜杠命令与 `/hunt` 引擎只在 Claude Code，这条边界原仓明示、不是装漏了。

## 范围外诚实卡（选型前先看）

| 原仓明示故意不做 | 说明（原仓口径） |
|---|---|
| 内网 AD 攻击 | BloodHound、Kerberoasting、DCSync、Pass-the-Hash 这类：操作风险画像不同，要另一套工具与判断，原仓说留给将来的另一套包 |
| C2 框架 | Cobalt Strike、Sliver、Mythic 等，与外部-only 的委托模型不合 |
| 后渗透与持久化 | LSASS 转储、金银票据、持久化驻留、令牌窃取——都发生在边界已破之后 |
| 绕检测 | AMSI 绕过、ETW 修补、AV/EDR 绕过，与 C2 手艺同源 |
| iOS、硬件、RF、ICS 与二进制利用 | 按设计不在范围内 |

它只管外部攻击面：从互联网可达、不用先攻陷内网端点的那一面。你的委托若包含内网接管与横向移动，这套包帮不上那几段——原仓宁可先说清，也不让你干到一半才发现。

## 诚实标注区

- **势头数据**：8,611 ★ / 1,306 forks、2 个 release（2026-11-17 原仓页与 gh API 实测，证据 A）；今日第三方榜位双榜第 1、单日 +1K 星以上为第三方统计口径（证据 B）。
- **双许可证**：代码（脚本与 Python 助手）MIT；内容（方法论、词表、规则与文档）CC BY 4.0，复用要署名 Sachin Sharma / Claude-BugHunter 并链回原仓。
- **模型中途切换**：原仓提醒，Opus 5 上一小类高风险网络请求会回落到 Opus 4.8 作答而不是被拒，长任务里容易看漏、误以为模型变笨了；想关掉自动切换在 Settings → Capabilities 里关。
- **先守规矩再谈手法**：这张的第一屏就是授权卡——猎手先证明目标在范围内，过 7 问门再提交，这正是它和满屏攻击口号的同类页拉开距离的地方。

---

## English (summary)

Claude-BugHunter (8,611 stars / 1,306 forks as of 2026-11-17, 2 releases; code MIT, content CC BY 4.0) is a bug-bounty and external red-team skill bundle for Claude Code: 83 skills that auto-load by topic — you describe what you are testing in plain language and the relevant skill attaches itself. Its patterns are distilled from 681 disclosed HackerOne reports, 433 of them individually cited and auditable, across 24 core vulnerability classes. Read the authorization card first: the bundle is for assets you own or have written authorization to assess (in-scope bounty targets, pentest engagement letters, CTFs, your own systems), and its 7-Question Gate fires before anything is submitted — Q3 asks whether the asset is in scope, Q2 whether the impact is on the program's accepted list. It explicitly excludes weaponizing 0-days against unauthorized targets, post-exploitation tooling, malware development and mass-targeting infrastructure. Anthropic's own runtime safeguards can refuse even authorized in-scope work; the supported route is the free, application-based Cyber Verification Program (CVP), not rewording an offensive engagement to look defensive. Four layers: Think (methodology and red-team mindset), Hunt webapps (58 hunt-* skills), Hit the perimeter (M365/Entra, Okta, vCenter, SSL-VPN appliances, SharePoint, cloud IAM — 2024–2026 CVE chains plus post-credential escalation), Ship it (validation gate, VRT-aware reporting, evidence hygiene). Two install routes: the plugin route (`/plugin marketplace add elementalsouls/Claude-BugHunter`, then `/plugin install claude-bughunter@elementalsouls`) loads all 83 skills plus 15 slash commands namespaced, with updates, but the `cbh` CLI is a separate pipx install and the `hunt` scaffolder is clone-only; the copy route (clone, then `scripts/install.sh` or `install.ps1`) copies everything into `~/.claude/` and adds both `cbh` and the scaffolder. One inconsistency, stated honestly: one heading in the upstream repo says 82 skills while the body and catalog say 83 — the body wins. The same SKILL.md files install into OpenCode, Codex CLI, Hermes and Antigravity, but slash commands and the /hunt engine stay Claude-Code-only by design. Deliberately out of scope, and stated up front rather than discovered mid-engagement: internal Active Directory attacks, C2 frameworks, post-exploitation and persistence, evasion, iOS/hardware/RF/ICS and binary exploitation. Versus the companion sheets in this series: codex-security is a vendor scanner CLI plus SDK plus CI, security-audit is an audit-methodology skill for agents; this one is a community methodology bundle distilled from real disclosed reports.

---

## Español (guía rápida — traducción de estudio, pendiente de revisión por un hablante nativo)

**Una metodología de cazador de recompensas para Claude Code — pero lee primero la tarjeta de autorización: solo activos propios o con autorización escrita, y nada se envía sin pasar la puerta de las 7 preguntas.**

Claude-BugHunter (8.611 estrellas / 1.306 forks a 17 de noviembre de 2026, 2 releases; código MIT, contenido CC BY 4.0) es un paquete de skills de bug bounty y red team externo para Claude Code: 83 skills que se cargan solas por tema — describes con palabras normales qué estás probando y la skill correspondiente se activa sin invocarla por nombre. Sus patrones se destilaron de 681 informes divulgados de HackerOne, 433 de ellos citados uno a uno y auditables, en 24 clases centrales de vulnerabilidades.

Tarjeta de autorización, fijada antes de tocar nada: el paquete es para activos que posees o que tienes autorización escrita para evaluar (objetivos dentro del alcance de un programa de recompensas, cartas de encargo de pentest, CTF, tus propios sistemas), y su puerta de validación de 7 preguntas se dispara antes de enviar cualquier hallazgo — la Q3 pregunta si el activo está en alcance y la Q2 si el impacto está en la lista aceptada por el programa. Excluye de forma expresa: convertir 0-days en armas contra objetivos no autorizados, herramientas de post-explotación, desarrollo de malware e infraestructura de ataque masivo. Ojo: las protecciones en tiempo real de Anthropic pueden rechazar incluso trabajo autorizado y en alcance; la vía oficial es el Cyber Verification Program (CVP), gratuito y por solicitud — no reescribir un encargo ofensivo con palabras defensivas para esquivar el clasificador.

Cuatro capas: Think (metodología y mentalidad de red team), Hunt webapps (58 skills hunt-* por clase de vulnerabilidad), Hit the perimeter (cadenas CVE 2024–2026 de M365/Entra, Okta, vCenter, appliances SSL-VPN, SharePoint e IAM en la nube, más escalada tras obtener credenciales) y Ship it (puerta de validación, reportes con criterio VRT e higiene de evidencias). Composición de las 83: 58 de caza web, 10 de plataformas empresariales, 6 de reporte y validación, 5 de reconocimiento y OSINT, 4 de metodología; más 15 comandos de barra y un motor que mapea la superficie de ataque y enruta cada hallazgo a su skill. Dos rutas de instalación: la de plugin (`/plugin marketplace add elementalsouls/Claude-BugHunter` y luego `/plugin install claude-bughunter@elementalsouls`) carga todo con espacio de nombres y actualizaciones, pero la CLI `cbh` se instala aparte con pipx y el andamiaje `hunt` solo viene con el clon; la ruta de copia (clonar y ejecutar `scripts/install.sh` o `install.ps1`) lo copia todo a `~/.claude/` y añade `cbh` y el andamiaje. Dato honesto: un titular del repositorio dice 82 skills y el cuerpo dice 83; vale el cuerpo. Los mismos archivos SKILL.md se instalan en OpenCode, Codex CLI, Hermes y Antigravity, pero los comandos de barra y el motor /hunt son solo de Claude Code por diseño. Fuera de alcance, declarado por adelantado: ataques a Active Directory interno, frameworks C2, post-explotación y persistencia, evasión, iOS/hardware/RF/ICS y explotación binaria. Esta página es una síntesis con mis propias palabras a partir de la documentación pública del proyecto, no una traducción de su README.

---

## Português (guia rápido — tradução de estudo, aguardando revisão de um falante nativo)

**Uma metodologia de caçador de recompensas para o Claude Code — mas leia primeiro o cartão de autorização: só ativos próprios ou com autorização por escrito, e nada é enviado sem passar pelo portão das 7 perguntas.**

O Claude-BugHunter (8.611 estrelas / 1.306 forks em 17 de novembro de 2026, 2 releases; código MIT, conteúdo CC BY 4.0) é um pacote de skills de bug bounty e red team externo para o Claude Code: 83 skills que carregam sozinhas por tema — você descreve com palavras comuns o que está testando e a skill certa se ativa sem ser chamada pelo nome. Os padrões foram destilados de 681 relatórios divulgados do HackerOne, 433 deles citados um a um e auditáveis, em 24 classes centrais de vulnerabilidades.

Cartão de autorização, definido antes de tocar em qualquer coisa: o pacote é para ativos que você possui ou tem autorização por escrito para avaliar (alvos dentro do escopo de um programa de recompensas, cartas de contratação de pentest, CTF, seus próprios sistemas), e o portão de validação de 7 perguntas dispara antes de qualquer envio — a Q3 pergunta se o ativo está no escopo e a Q2 se o impacto está na lista aceita pelo programa. Exclui expressamente: transformar 0-days em armas contra alvos não autorizados, ferramentas de pós-exploração, desenvolvimento de malware e infraestrutura de ataque em massa. Atenção: as proteções em tempo real da Anthropic podem recusar até trabalho autorizado e dentro do escopo; o caminho oficial é o Cyber Verification Program (CVP), gratuito e por solicitação — não reescrever um trabalho ofensivo com palavras defensivas para driblar o classificador.

Quatro camadas: Think (metodologia e mentalidade de red team), Hunt webapps (58 skills hunt-* por classe de vulnerabilidade), Hit the perimeter (cadeias CVE 2024–2026 de M365/Entra, Okta, vCenter, appliances SSL-VPN, SharePoint e IAM em nuvem, mais escalada após obter credenciais) e Ship it (portão de validação, relatórios com critério VRT e higiene de evidências). Composição das 83: 58 de caça web, 10 de plataformas empresariais, 6 de relatório e validação, 5 de reconhecimento e OSINT, 4 de metodologia; mais 15 comandos de barra e um motor que mapeia a superfície de ataque e roteia cada achado para a sua skill. Duas rotas de instalação: a de plugin (`/plugin marketplace add elementalsouls/Claude-BugHunter` e depois `/plugin install claude-bughunter@elementalsouls`) carrega tudo com namespace e atualizações, mas a CLI `cbh` se instala à parte com pipx e o andaime `hunt` só vem com o clone; a rota de cópia (clonar e rodar `scripts/install.sh` ou `install.ps1`) copia tudo para `~/.claude/` e adiciona `cbh` e o andaime. Dado honesto: um título do repositório diz 82 skills e o corpo diz 83; vale o corpo. Os mesmos arquivos SKILL.md instalam em OpenCode, Codex CLI, Hermes e Antigravity, mas os comandos de barra e o motor /hunt são só do Claude Code por design. Fora de escopo, declarado de antemão: ataques a Active Directory interno, frameworks C2, pós-exploração e persistência, evasão, iOS/hardware/RF/ICS e exploração binária. Esta página é uma síntese com as minhas próprias palavras a partir da documentação pública do projeto, não uma tradução do README dele.

---

## 来源与声明

- 灵感来源 / Source / Fuente / Fonte: [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)（2026-11-17 实测 8,611 ★ / 1,306 forks，2 个 release；代码 MIT、内容 CC BY 4.0，星数为同日 GitHub 实测）
- 本仓是个人学习整理：内容用我自己的话总结自上游公开文档，不搬运原文，不冒充官方；授权边界、装法与数字以 2026-11-17 的上游 README 为准，上游迭代后请以官方文档为最终依据。安全研究只适用于你拥有或有书面授权的资产。
- 西语、葡语部分为学习译稿，待母语校对。Las secciones en español y portugués son traducciones de estudio pendientes de revisión nativa.
- License: MIT © 2026 Guangyi Zhao（本仓自有内容；上游项目代码 MIT、内容 CC BY 4.0）

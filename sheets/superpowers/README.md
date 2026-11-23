# Superpowers 速查表 | Superpowers Cheatsheet | Guía rápida de Superpowers

> 一页看懂 Superpowers：给编程 agent 装上一整套软件开发方法论——动手前先把需求问清，设计分段给你确认，再拆成一口一口的实施计划，子代理逐个任务执行、全程强制 TDD，任务之间过代码审查，最后收尾分支。Skills 按场景自动触发，你不用背命令。

- 上游项目：[obra/superpowers](https://github.com/obra/superpowers)（2026-10-30 实测 309,204 ★ / 27,502 forks）
- 宿主：Claude Code / Codex / Cursor / Gemini CLI / Copilot CLI / OpenCode / Pi / Qwen 等 17 个编程 agent 宿主
- 本页结构：中文主文 → English → Español → Português

---

Apoyo y más: [GitHub Sponsors](https://github.com/sponsors/Ezra-Zhao) · [Gumroad — plantillas y cuadernos que uso](https://ezraflow28.gumroad.com) · [Ko-fi](https://ko-fi.com/ezra777zhao)

## 七步工作流一图流

| 步骤 | 触发的 skill（自动） | 产出什么 |
|---|---|---|
| 1. 问清需求 | brainstorming | agent 先连环提问，把模糊想法逼成明确需求，不许上来就写代码 |
| 2. 设计确认 | brainstorming（续） | 设计分小节逐段给你看，你点头一段、锁定一段 |
| 3. 写实施计划 | writing-plans | 拆成每个 2–5 分钟能做完的小任务，写明文件、步骤和验证方式 |
| 4. 逐任务执行 | subagent-driven-development | 每个任务派一个新子代理执行，主会话只做调度，不被上下文拖垮 |
| 5. 强制 TDD | test-driven-development | 红（先写失败测试）→ 绿（最小实现）→ 重构，没测试不算完成 |
| 6. 任务间审查 | requesting / receiving-code-review | 每个任务之间过一轮代码审查，问题在下一个任务开始前清掉 |
| 7. 收尾分支 | finishing-a-development-branch | 合并、开 PR 或清理分支，给你收尾选项，不留半截活 |

核心就一句：**agent 越是想跳步，流程越是把它按回座位上。**

## 安装：每个宿主单独装一遍

Superpowers 不是一个全局开关——你用几个宿主，就要在每个宿主里各装一次，漏装的那个宿主里它不存在。

| 宿主 | 装法（一行口径，细节以上游 README 对应宿主一节为准） |
|---|---|
| Claude Code | 插件市场安装：`/plugin marketplace add obra/superpowers-marketplace` 后 `/plugin install superpowers@superpowers-marketplace` |
| Codex | 按上游 README 的 Codex 一节接入其插件/技能目录 |
| Cursor | 按上游 README 的 Cursor 一节安装（规则+技能两部分都要） |
| Gemini CLI | 按上游 README 的 Gemini CLI 一节接入扩展/技能 |
| GitHub Copilot CLI | 按上游 README 的 Copilot CLI 一节安装 |
| OpenCode / Pi / Qwen 等其余宿主 | 各有独立一节，逐个照装，不要假设装完一个全都有 |

## 验证装对没有（只用一招）

新开一个会话，只说一句：`Let's make a react todo list`。

- **装对了**：agent 不写代码，先启动 brainstorming 追问你（给谁用？要不要持久化？……）。
- **没装对**：agent 直接开始建文件写代码——回安装步骤查漏装了哪个环节。

## 诚实标注区

- **和 mattpocock/skills 不是一回事**：那套是 38 个工程纪律 skill 的工具箱，你自己挑着用；Superpowers 是一条从需求到合并的完整流水线，流程是强制串起来的，宿主覆盖面也宽得多。两者可以共存，定位不同。
- **token 不是免费的**：提问、计划、子代理、审查每一环都烧 token。换来的是返工变少、方向不跑偏——值不值看你被 agent 带偏过几次。
- **流程有摩擦**：小修小补（改个文案、挪个按钮）走全流程会显得重；它真正的战场是「一上来就动手必然返工」的中大型任务。
- **skills 自动触发≠不用管**：设计确认环节是你最后的低成本纠偏点，逐段认真看，别一路回车。

---

## English (summary)

Superpowers (by obra, ~309k stars as of 2026-10-30) installs a complete software-development methodology into your coding agent as auto-triggering skills: brainstorming first (the agent must interview you before touching code), design presented in sections for your approval, a written implementation plan broken into 2–5 minute tasks, subagent-driven execution task by task, enforced TDD (red–green–refactor), code review between tasks, and a structured branch-finishing step at the end.

Install is **per host**: Claude Code, Codex, Cursor, Gemini CLI, Copilot CLI, OpenCode, Pi, Qwen and more — 17 hosts, each with its own install section in the upstream README. Installing it in one host does nothing for the others. Verify a correct install by opening a fresh session and saying "Let's make a react todo list": a correct install asks questions first; a broken one starts writing code immediately.

Honest notes: this is a full pipeline, not a toolbox — unlike mattpocock/skills (38 standalone engineering-discipline skills). The pipeline burns real tokens at every stage; what you buy is fewer wrong-direction rewrites. For tiny edits the process feels heavy; it earns its keep on medium and large tasks.

---

## Español (guía rápida — traducción de estudio, pendiente de revisión por un hablante nativo)

Superpowers (de obra, ~309 mil estrellas en octubre de 2026) instala en tu agente de programación una metodología completa de desarrollo, en forma de skills que se activan solas:

1. **Brainstorming primero**: el agente te entrevista antes de tocar código; nada de escribir a ciegas.
2. **Diseño por secciones**: te muestra el diseño en partes y tú apruebas cada una.
3. **Plan de implementación**: tareas de 2–5 minutos, con archivos y verificación definidos.
4. **Ejecución con subagentes**: cada tarea la hace un subagente nuevo; la sesión principal solo coordina.
5. **TDD obligatorio**: rojo → verde → refactorizar. Sin prueba, no está terminado.
6. **Revisión de código entre tareas**: los problemas se limpian antes de seguir.
7. **Cierre de rama ordenado**: fusionar, abrir PR o limpiar, sin trabajo a medias.

**Instalación**: es **por anfitrión** — Claude Code, Codex, Cursor, Gemini CLI, Copilot CLI, OpenCode, Pi, Qwen y más (17 en total). En Claude Code: `/plugin marketplace add obra/superpowers-marketplace` y luego `/plugin install superpowers@superpowers-marketplace`. Para el resto, sigue la sección de tu anfitrión en el README oficial: instalarlo en uno no lo activa en los demás.

**Cómo comprobar que quedó bien**: abre una sesión nueva y escribe «Let's make a react todo list». Si el agente empieza a hacerte preguntas, está bien instalado; si empieza a escribir código, falta un paso.

**Notas honestas**: no es una caja de herramientas sueltas (eso es mattpocock/skills, 38 skills de disciplina); esto es una línea de producción completa, de los requisitos al merge. Cada etapa consume tokens: lo que compras es dejar de rehacer trabajo en la dirección equivocada. Para cambios diminutos el proceso pesa; donde rinde es en tareas medianas y grandes.

---

## Português (guia rápido — tradução de estudo, aguardando revisão de um falante nativo)

O Superpowers (de obra, ~309 mil estrelas em outubro de 2026) instala no seu agente de programação uma metodologia completa de desenvolvimento, na forma de skills que disparam sozinhas:

1. **Brainstorming primeiro**: o agente entrevista você antes de tocar no código; nada de sair codando.
2. **Design por seções**: ele mostra o design em partes e você aprova cada uma.
3. **Plano de implementação**: tarefas de 2–5 minutos, com arquivos e verificação definidos.
4. **Execução com subagentes**: cada tarefa é feita por um subagente novo; a sessão principal só coordena.
5. **TDD obrigatório**: vermelho → verde → refatorar. Sem teste, não terminou.
6. **Revisão de código entre tarefas**: os problemas são limpos antes de seguir.
7. **Fechamento de branch organizado**: merge, PR ou limpeza, sem trabalho pela metade.

**Instalação**: é **por hospedeiro** — Claude Code, Codex, Cursor, Gemini CLI, Copilot CLI, OpenCode, Pi, Qwen e mais (17 no total). No Claude Code: `/plugin marketplace add obra/superpowers-marketplace` e depois `/plugin install superpowers@superpowers-marketplace`. Para os demais, siga a seção do seu hospedeiro no README oficial: instalar em um não ativa nos outros.

**Como conferir se instalou certo**: abra uma sessão nova e escreva "Let's make a react todo list". Se o agente começar a fazer perguntas, está certo; se começar a escrever código, faltou um passo.

**Notas honestas**: não é uma caixa de ferramentas avulsas (isso é o mattpocock/skills, 38 skills de disciplina); isto é uma linha de produção completa, do requisito ao merge. Cada etapa consome tokens: o que você compra é parar de refazer trabalho na direção errada. Para mudanças minúsculas o processo pesa; onde ele rende é em tarefas médias e grandes.

---

## 来源与声明

- 灵感来源 / Source / Fuente / Fonte: [obra/superpowers](https://github.com/obra/superpowers)
- 本仓是个人学习整理：内容用我自己的话总结自上游公开文档，不搬运原文；安装命令与流程细节以 2026-10-30 的上游 README 为准，上游迭代很快，请以官方文档为最终依据。
- 西语、葡语部分为学习译稿，待母语校对。Las secciones en español y portugués son traducciones de estudio pendientes de revisión nativa.
- License: MIT © 2026 Guangyi Zhao

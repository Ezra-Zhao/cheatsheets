# Claude Code Game Studios 速查表 | Game Studios Cheatsheet | Guía rápida

> 一页看懂 Claude-Code-Game-Studios：把一个 Claude Code 会话变成一家游戏工作室——49 个 agent 按真实工作室的三层架构分工，74 个 slash 命令从头脑风暴一路管到发布清单，Godot 4 / Unity / Unreal 5 三个引擎都有专人伺候。

- 上游项目：[Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios)（2026-10-30 实测 30,209 ★ / 4,142 forks，模板仓）
- 平台：Claude Code（桌面/CLI 均可，工作区是一个 git 模板仓）
- 本页结构：中文主文 → English → Español → Português

---

Apoyo y más: [GitHub Sponsors](https://github.com/sponsors/Ezra-Zhao) · [Gumroad — plantillas y cuadernos que uso](https://ezraflow28.gumroad.com) · [Ko-fi](https://ko-fi.com/ezra777zhao)

## 工作室编制：三层 49 人

| 层级 | 干什么 |
|---|---|
| 总监层 | 守愿景和边界：创意总监、技术总监、制作人——决定做什么、不做什么 |
| 部门主管 | 游戏设计、程序、美术、音频、QA 等部门负责人，把总监的决定拆成部门计划 |
| 专家层 | 真正动手的人；其中 Godot 4、Unity、Unreal 5 三个引擎各配 5 名专家（渲染/玩法/UI/资源管线等） |

外加三件套：**74 个 slash 命令**（从 `/brainstorm` 到 `/launch-checklist`）、**15 个 hooks**（在关键动作前后自动校验）、**62 份文档模板**（GDD、关卡文档、QA 计划等现成格式）。

## 三步起步卡

1. **clone 模板仓**：把上游仓当模板拿下来（或 GitHub 上 Use this template），得到完整的工作室目录结构。
2. **在根目录开 claude**：⚠️ 必须在模板仓**根目录**启动 Claude Code。开进 `src/` 等子目录会跳过 hooks，工作室等于没上班。
3. **跑 `/start`**：按向导选引擎、定项目，它把编制和流程都激活起来。

## Rigor 三档怎么选

| 档位 | 适合 | 特点 |
|---|---|---|
| minimal（默认） | game jam、快速原型、周末项目 | 速度优先，文档最少，先把能玩的东西做出来 |
| standard | 正经独立项目 | 设计文档、测试计划齐全，节奏和留痕平衡 |
| full | 团队/长期/要交付的项目 | 全流程全留痕，每一步都有文档和评审 |

**诚实数据（上游自测）**：standard 档曾在写下第一行游戏代码之前先写了 **30 份文档**，盲评结果反而排最后。流程买的是**可追溯**（谁定的、为什么这么定、改过几版），不是自动「更好玩」。jam 冲刺就老老实实 minimal。

## 按阶段选命令（速查）

| 阶段 | 优先用的命令类型 |
|---|---|
| 立项/设计 | `/brainstorm` 起头，接着 GDD 类命令把玩法、循环、关卡写成文档 |
| 美术/音频 | 风格定调与资源清单类命令，先定规范再批量产出 |
| 架构/程序 | 引擎专家 agent 接手（Godot 走 `/setup-engine` 生成 project.godot 是全仓最顺的一条路） |
| 故事冲刺 | 叙事/关卡推进类命令，按里程碑拆冲刺 |
| QA | 测试计划、bug 分级类命令，配合 hooks 自动校验 |
| 发布 | `/launch-checklist` 收口，逐项核对再出包 |

## 诚实标注区

- **模板仓不含游戏成品**：它给你的是编制、流程和模板，游戏还得你（和 agent 们）真做出来。
- **parse check 不算跑通**：代码过语法检查≠游戏能玩。每个里程碑必须**真跑起来、截图验收**，原仓自己也是这么写明的。
- **文档会堆**：档位选高了，文档产量会超过代码产量；按项目体量选档，中途可降档，别硬撑。
- **引擎专家不对称**：三引擎都有专家，但 Godot 路径打磨得最顺（setup 直接生成工程文件），Unity/Unreal 项目要预留更多手工对接时间。

---

## English (summary)

Claude-Code-Game-Studios (by Donchitos, ~30.2k stars and 4,142 forks as of 2026-10-30) is a template repository that turns one Claude Code session into a game studio: 49 agents in a real three-tier studio hierarchy (directors guarding the vision, department leads, and hands-on specialists — including 5 specialists each for Godot 4, Unity and Unreal 5), 74 slash commands from `/brainstorm` to `/launch-checklist`, 15 auto-checking hooks, and 62 document templates.

Start in three steps: clone/use the template, launch `claude` **in the repository root** (starting inside `src/` skips the hooks and the studio never clocks in), then run `/start`. Pick your rigor level deliberately: minimal (default) for jams and prototypes, standard for serious indie work, full for long team projects. The upstream's own blind test is the honest warning — standard mode produced 30 documents before the first line of game code and ranked last in blind review. Process buys traceability, not fun.

The template ships no finished game, and a parse check is not a playable build: run it and screenshot every milestone.

---

## Español (guía rápida — traducción de estudio, pendiente de revisión por un hablante nativo)

Claude-Code-Game-Studios (de Donchitos, ~30,2 mil estrellas y 4.142 forks en octubre de 2026) es una plantilla que convierte una sesión de Claude Code en un estudio de videojuegos:

- **49 agentes en tres niveles**: directores que cuidan la visión, jefes de departamento y especialistas que hacen el trabajo. Godot 4, Unity y Unreal 5 tienen 5 especialistas cada uno.
- **74 comandos slash**, de `/brainstorm` a `/launch-checklist`.
- **15 hooks** que verifican automáticamente los pasos clave.
- **62 plantillas de documentos** (GDD, niveles, planes de QA).

**Arranque en tres pasos**: 1) clona la plantilla o usa «Use this template»; 2) abre `claude` **en la raíz del repositorio** — si lo abres dentro de `src/`, los hooks no cargan y el estudio nunca empieza; 3) ejecuta `/start` y elige motor y proyecto.

**Niveles de rigor**: minimal (por defecto) para game jams y prototipos; standard para proyectos indie serios; full para equipos y proyectos largos. Dato honesto del propio repositorio: en una prueba ciega, el modo standard escribió 30 documentos antes de la primera línea de código del juego y quedó último en la evaluación. El proceso compra trazabilidad, no diversión automática.

**Ojo**: la plantilla no incluye ningún juego terminado, y que el código pase una revisión de sintaxis no significa que el juego funcione. Hay que ejecutarlo y verificar con capturas en cada hito.

---

## Português (guia rápido — tradução de estudo, aguardando revisão de um falante nativo)

O Claude-Code-Game-Studios (de Donchitos, ~30,2 mil estrelas e 4.142 forks em outubro de 2026) é um template que transforma uma sessão do Claude Code num estúdio de jogos:

- **49 agentes em três camadas**: diretores que guardam a visão, chefes de departamento e especialistas que põem a mão na massa. Godot 4, Unity e Unreal 5 têm 5 especialistas cada.
- **74 comandos slash**, do `/brainstorm` ao `/launch-checklist`.
- **15 hooks** que verificam automaticamente as etapas-chave.
- **62 templates de documentos** (GDD, fases, planos de QA).

**Começo em três passos**: 1) clone o template ou use "Use this template"; 2) abra o `claude` **na raiz do repositório** — se abrir dentro de `src/`, os hooks não carregam e o estúdio nunca começa a trabalhar; 3) rode `/start` e escolha engine e projeto. O caminho do Godot é o mais redondo: o `/setup-engine` já gera o `project.godot`.

**Níveis de rigor**: minimal (padrão) para game jams e protótipos; standard para projetos indie sérios; full para equipes e projetos longos. Dado honesto do próprio repositório: num teste cego, o modo standard escreveu 30 documentos antes da primeira linha de código do jogo e ficou em último na avaliação. O processo compra rastreabilidade, não diversão automática.

**Atenção**: o template não inclui nenhum jogo pronto, e passar numa checagem de sintaxe não significa que o jogo roda. Execute e confira com capturas a cada marco.

---

## 来源与声明

- 灵感来源 / Source / Fuente / Fonte: [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios)
- 本仓是个人学习整理：内容用我自己的话总结自上游公开文档，不搬运原文；编制数量与命令以 2026-10-30 的上游 README 为准，上游迭代很快，请以官方文档为最终依据。
- 西语、葡语部分为学习译稿，待母语校对。Las secciones en español y portugués son traducciones de estudio pendientes de revisión nativa.
- License: MIT © 2026 Guangyi Zhao

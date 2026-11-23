# Astryx 速查表 | Astryx Cheatsheet | Guía rápida de Astryx

**Facebook、Instagram 背后那套组件开源了 —— 但先看门槛卡：React 19 和 Beta 这两关过不了，就先别上车**

> 一页看懂 Meta 的 Astryx：它在 Meta 内部长了八年，是公司内用量最大的设计系统，撑着 13,000+ 个应用（Meta 内部口径）。现在开源出来：150+ 无障碍组件、品牌级主题、暗色模式、现成模板和一套 CLI 一次给齐，基于 React 19+ 与 StyleX。人和 AI agent 用同一套 API、文档与 CLI 搭界面——这正是它眼下最值钱的地方：agent 生成的界面，不再各长各样。

- 上游项目：[meta/astryx](https://github.com/meta/astryx)（2026-11-09 实测 19,423 ★ / 1,485 forks，MIT；47 个 release；当前仍是 Beta）
- 平台：React 19+、StyleX；导入预构建 CSS、用带类型的 React 组件，不需要构建插件，也不用先采纳某个样式库
- 本页结构：中文主文 → English → Español → Português

---

Apoyo y más: [GitHub Sponsors](https://github.com/sponsors/Ezra-Zhao) · [Gumroad — plantillas y cuadernos que uso](https://ezraflow28.gumroad.com) · [Ko-fi](https://ko-fi.com/ezra777zhao)

## 先看门槛卡（过不了就先别往下看）

| 门槛 | 实际情况（原仓自述） |
|---|---|
| React 版本 | 必须 React 19 或更高；`react` 与 `react-dom` 是 `@astryxdesign/core` 的 peer 依赖。老项目升不上去的，后面都不用看了 |
| 成熟度 | 当前仍是 **Beta**，版本在 0.x 段，API 还可能变。拿它上生产，先自己掂量 |
| 图表 | `@astryxdesign/vega`（Vega/Vega-Lite 封装）和 `@astryxdesign/charts`（图表组件）只发了 npm 的 `@canary` 预览标签，**没有稳定版**。重度依赖图表的，先想清楚 |
| 实验包 | `@astryxdesign/lab`（实验组件）只在 Meta 内部给 Storybook 和沙盒用，**没有发到 npm**，外面装不到 |

## 它是什么、不是什么

| 是 | 不是 |
|---|---|
| 一整套设计系统：150+ 无障碍组件 + 主题系统 + 暗色模式 + 模板 + CLI，成套交付（组件数为原仓口径） | 不是组件拼装店：它给的是现成系统，不是让你自己一件件攒 |
| 内部开放：组件可以在任意层级组合，底层构件直接导出；要改深处，swizzle 把组件完整源码弹进你的项目、归你所有 | 不是黑盒：没有把内部锁死在顶层 API 后面 |
| 样式不锁定：它自己用 StyleX 写样式，但对使用者不可见；用 `className` 就能覆盖——Tailwind、CSS Modules、纯 CSS 都行 | 不要求你为了它换掉现有的样式方案 |
| 主题即一组 CSS 自定义属性覆盖：设计师改主题，不用 fork，也不用包一层组件源码 | 定制不靠魔改源码，靠主题 |
| 为人和 agent 同步设计：API、文档、CLI 一起设计，人和 AI 助手照同一套方式构建 | 不是给人写完文档、再给 agent 凑一份：两边同源 |

## 装法一行版

三件套：core（组件）+ 一个主题 + StyleX；CLI 另装。

```bash
npm install @astryxdesign/core @astryxdesign/theme-neutral @stylexjs/stylex
npm install -D @astryxdesign/cli        # 项目装
npm i -g @astryxdesign/cli              # 全局装
```

（pnpm / yarn 的等价命令见原仓 README。）

- **项目装还是全局装？原仓推荐两个都装。** 全局装让 `astryx` 命令在任何文件夹可用、这台机器上的每个编程 agent 都认识 Astryx；在项目里运行时，它跑的仍是该项目自己的版本。
- **给 agent 防坑的一步**：在 `package.json` 里加一条脚本，避免 AI 助手或新同事直接调 CLI 时报路径错误（原仓口径）：

```json
"scripts": {
  "astryx": "node node_modules/@astryxdesign/cli/clients/cli/bin/astryx.mjs"
}
```

之后用 `npm run astryx -- component --list` 这样调。

- 最简接入就是几行 CSS 导入加一个主题 Provider：没有构建插件，不用配 PostCSS 或 Babel。完整的 Next.js / Tailwind / Vite / CDN 接法见原仓 core 包的 README。

## 七个现成主题，先选哪个

原仓自带七个 `theme-*` 包，都能再定制。没想好就从 neutral 开始——它是原仓安装示例用的默认主题；其余六个先去 Storybook 里看过效果再定，别凭名字拍板。

| 主题 | 一句话 |
|---|---|
| neutral | 默认起点：原仓装法示例用的就是它，中性百搭，先拿它跑通再谈换 |
| butter | 奶油系，名字指向暖黄、柔和的观感 |
| chocolate | 巧克力系，暖棕深色调方向 |
| matcha | 抹茶绿，带绿色气质 |
| stone | 石灰调，冷静克制的灰 |
| gothic | 哥特风，暗色、戏剧感强 |
| y2k | 千禧复古风，七个里个性最张扬的一个 |

（后六条是按主题名给的第一印象，不是原仓的官方描述；实际色板与对比度以原仓 Storybook 的主题展示为准。）

## 与 shadcn / MUI 三行对照

| 问 | Astryx | shadcn/ui | MUI |
|---|---|---|---|
| 要现成系统还是拼装件 | 现成整套系统：组件、主题、模板、CLI 成套交付 | 拼装件：组件源码复制进你的项目，系统要自己组装 | 现成组件库：组件齐全，设计语言与主题是它自己的一套 |
| 样式怎么覆盖 | 不锁样式：Tailwind、CSS Modules、纯 CSS 都能用 className 覆盖 | 源码在你项目里，直接改 | 顺着它的主题系统来，深度定制要走它的路子 |
| 想改组件内部 | swizzle 把组件源码弹进项目归你所有；也可以任意层级组合底层构件 | 源码本来就在你手里 | 多数时候包一层或用它的扩展点，深改成本高 |

选型一句话：想要大厂成套系统加 agent 同源工具链、项目又能上 React 19，先看 Astryx；想把组件源码攥在自己手里慢慢拼，shadcn；要成熟稳定的传统组件库，MUI 仍是稳妥选项。

## agent 怎么用

- CLI 全局装完，这台机器上的每个编程 agent 都能直接调 `astryx` 查组件文档、拿模板、跑脚手架和 codemod，不用你逐个项目教。
- 上面那条 `package.json` 脚本别省：原仓专门写了它，就是防 agent 直接调 CLI 时路径出错。
- 人和 agent 共用同一套 API 与文档，等于 agent 写出来的界面和设计师手里的规范是同一套东西——这是 Astryx 对当下最实在的卖点：治 agent 生成界面各长各样。

## 诚实标注区（这一栏是这张速查的命）

- **组件数口径打架**：原仓 README 写 150+，外部报道有 90+ 一说，两边没统一。本页只写 **150+ 并标注为原仓口径**，引用时别当成第三方核实过的数字。
- **13,000+ 个应用是 Meta 内部口径**：来自原仓自述（它在 Meta 内部撑起的应用数），外部无法复核，标证据 B。
- **Beta 就是 Beta**：主题包现为 0.7.12 这类 0.x 版本，API 可能变；图表只有 canary、lab 没发 npm——这三条都写在门槛卡里，上车前自己认。
- **势头数据**：19,423 ★ / 1,485 forks（2026-11-09 原仓实测，证据 A），fork 率约 8%；近 7 天约 +4,890 星为第三方统计口径（证据 B）。势头是真，但别拿势头代替门槛判断。

---

## English (summary)

Astryx (19,423 stars / 1,485 forks as of 2026-11-09, MIT, still in Beta) is Meta's design system: it grew inside Meta over eight years into the company's most-used design system, powering 13,000+ apps (Meta's own figure). It ships 150+ accessible components (upstream's count), brand-level theming, dark mode, ready-made templates and a CLI as one system, built on React 19+ and StyleX. Check the gates first: React 19 or later is required (react and react-dom are peer dependencies); the chart packages `@astryxdesign/vega` and `@astryxdesign/charts` exist only under npm's `@canary` tag, with no stable release; `@astryxdesign/lab` is not published to npm at all. Install with `npm install @astryxdesign/core @astryxdesign/theme-neutral @stylexjs/stylex`, and install the CLI both per project (`npm install -D @astryxdesign/cli`) and globally (`npm i -g @astryxdesign/cli`) — upstream recommends both, so every coding agent on the machine knows Astryx, while project runs still use the project's own version. Add the `astryx` script shown in the upstream README to your package.json to avoid path errors when agents invoke the CLI directly. Seven ready-made themes ship (neutral, butter, chocolate, matcha, stone, gothic, y2k); start with neutral and preview the rest in Storybook. Styling is not locked in: override through className with Tailwind, CSS modules or plain CSS, compose building blocks at any level, and swizzle ejects a component's full source into your project when you need to own it. Versus shadcn/ui (copy-in components you assemble into a system yourself) and MUI (a mature library with its own theming system), Astryx is the full-system option designed so people and AI agents build from the same API, docs and CLI. Honest notes: the 150+ component count is upstream's figure (some coverage says 90+), the 13,000+ apps figure is Meta-internal and cannot be verified externally, and Beta means APIs can still change.

---

## Español (guía rápida — traducción de estudio, pendiente de revisión por un hablante nativo)

**Los componentes que están detrás de Facebook e Instagram ya son abiertos. Pero mira primero la tarjeta de requisitos: si no pasas React 19 y el estado Beta, mejor ni empezar.**

Astryx (19.423 estrellas / 1.485 forks a 9 de noviembre de 2026, MIT, todavía en Beta) es el sistema de diseño de Meta: creció dentro de la empresa durante ocho años hasta convertirse en su sistema de diseño más usado, con más de 13.000 aplicaciones apoyadas en él (cifra interna de Meta). Trae más de 150 componentes accesibles (cifra del repositorio original), temas de nivel de marca, modo oscuro, plantillas listas y una CLI, todo como un solo sistema, construido sobre React 19+ y StyleX.

Requisitos antes de instalar: React 19 o superior es obligatorio (`react` y `react-dom` son dependencias pares de `@astryxdesign/core`); los paquetes de gráficos `@astryxdesign/vega` y `@astryxdesign/charts` solo existen bajo la etiqueta `@canary` de npm, sin versión estable; y `@astryxdesign/lab` ni siquiera se publica en npm. Instalación: `npm install @astryxdesign/core @astryxdesign/theme-neutral @stylexjs/stylex`, más la CLI en los dos modos — en el proyecto (`npm install -D @astryxdesign/cli`) y global (`npm i -g @astryxdesign/cli`) — porque el repositorio original recomienda instalarla de las dos formas: así cualquier agente de programación de la máquina conoce Astryx, y dentro de un proyecto se ejecuta la versión de ese proyecto. Añade a tu `package.json` el script `astryx` que muestra el README original: evita errores de ruta cuando un agente llama a la CLI directamente.

Vienen siete temas listos (neutral, butter, chocolate, matcha, stone, gothic, y2k): empieza por neutral, que es el de los ejemplos de instalación, y mira los demás en Storybook antes de decidir. El estilo no queda bloqueado: se sobrescribe con `className` usando Tailwind, módulos CSS o CSS puro; los componentes se componen en cualquier nivel, y con swizzle el código fuente completo de un componente pasa a tu proyecto. Frente a shadcn/ui (componentes que copias y ensamblas tú mismo) y MUI (una biblioteca madura con su propio sistema de temas), Astryx es la opción de sistema completo, pensada para que personas y agentes de IA construyan con la misma API, la misma documentación y la misma CLI. Notas honestas: la cifra de «más de 150 componentes» es la del repositorio original (alguna cobertura externa habla de más de 90) y la de las 13.000 aplicaciones es interna de Meta, sin verificación externa posible; y Beta significa que la API todavía puede cambiar.

---

## Português (guia rápido — tradução de estudo, aguardando revisão de um falante nativo)

**Os componentes por trás do Facebook e do Instagram ficaram abertos. Mas olhe primeiro o cartão de requisitos: sem React 19 e sem aceitar o estado Beta, nem comece.**

O Astryx (19.423 estrelas / 1.485 forks em 9 de novembro de 2026, MIT, ainda em Beta) é o sistema de design da Meta: cresceu dentro da empresa por oito anos até virar o sistema de design mais usado por lá, sustentando mais de 13.000 aplicativos (número interno da Meta). Ele traz mais de 150 componentes acessíveis (número do repositório original), temas em nível de marca, modo escuro, modelos prontos e uma CLI, tudo como um sistema só, construído sobre React 19+ e StyleX.

Requisitos antes de instalar: React 19 ou superior é obrigatório (`react` e `react-dom` são dependências pares de `@astryxdesign/core`); os pacotes de gráficos `@astryxdesign/vega` e `@astryxdesign/charts` só existem sob a etiqueta `@canary` do npm, sem versão estável; e o `@astryxdesign/lab` nem é publicado no npm. Instalação: `npm install @astryxdesign/core @astryxdesign/theme-neutral @stylexjs/stylex`, mais a CLI dos dois jeitos — no projeto (`npm install -D @astryxdesign/cli`) e global (`npm i -g @astryxdesign/cli`) — porque o repositório original recomenda os dois: assim qualquer agente de programação da máquina conhece o Astryx, e dentro de um projeto roda a versão daquele projeto. Adicione ao `package.json` o script `astryx` mostrado no README original: ele evita erros de caminho quando um agente chama a CLI diretamente.

São sete temas prontos (neutral, butter, chocolate, matcha, stone, gothic, y2k): comece pelo neutral, que é o dos exemplos de instalação, e veja os outros no Storybook antes de decidir. O estilo não fica travado: dá para sobrescrever com `className` usando Tailwind, módulos CSS ou CSS puro; os componentes se compõem em qualquer nível, e com o swizzle o código-fonte completo de um componente passa para o seu projeto. Diante do shadcn/ui (componentes que você copia e monta por conta própria) e do MUI (uma biblioteca madura, com sistema de temas próprio), o Astryx é a opção de sistema completo, pensada para que pessoas e agentes de IA construam com a mesma API, a mesma documentação e a mesma CLI. Notas honestas: o número de «mais de 150 componentes» é o do repositório original (parte da cobertura externa fala em mais de 90) e o dos 13.000 aplicativos é interno da Meta, sem como verificar de fora; e Beta significa que a API ainda pode mudar.

---

## 来源与声明

- 灵感来源 / Source / Fuente / Fonte: [meta/astryx](https://github.com/meta/astryx)（文档站 astryx.atmeta.com；2026-11-09 实测 19,423 ★ / 1,485 forks，47 个 release）
- 本仓是个人学习整理：内容用我自己的话总结自上游公开文档，不搬运原文；门槛、装法与包状态以 2026-11-09 的上游 README 为准，星数以同日 GitHub 实测为准，上游迭代后请以官方文档为最终依据。
- 西语、葡语部分为学习译稿，待母语校对。Las secciones en español y portugués son traducciones de estudio pendientes de revisión nativa.
- License: MIT © 2026 Guangyi Zhao

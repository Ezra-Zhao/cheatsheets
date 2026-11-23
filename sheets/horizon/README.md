# Horizon 速查表 | Horizon Cheatsheet | Guía rápida de Horizon | Guia rápido do Horizon

> 一页看懂 Thysrael/Horizon：自托管的 AI 新闻雷达——把 RSS、Hacker News、Reddit、Telegram、X、GitHub、财经源等十路来源汇到一处，AI 按你给每个栏目定的评分标准（profile）打分、去重、补背景，每天生成一份排好序的 Markdown 简报。新闻不是太多，是没人替你先筛一遍——筛的标准还得你自己定。本页的独门部分：上游简报产物目前只出英文与中文，这里直接给西班牙语、葡萄牙语的 profile 模板，让西语、葡语用户也能跑出母语简报。

- 上游项目：[Thysrael/Horizon](https://github.com/Thysrael/Horizon)（2026-11-05 实测 12,848 ★ / 1,844 forks，MIT，0 个 release；根目录只有 README.md 英文版 + README_zh.md + README_ja.md，无西语、葡语版）
- 平台：Python + uv（推荐）或 Docker；简报产物为 Markdown，可发 GitHub Pages、邮件或 webhook
- 本页结构：中文主文 → English → Español → Português
- 西/葡语可直接抄用的模板文件：[examples/es-profile.md](examples/es-profile.md) · [examples/pt-profile.md](examples/pt-profile.md)

---

Apoyo y más: [GitHub Sponsors](https://github.com/sponsors/Ezra-Zhao) · [Gumroad](https://ezraflow28.gumroad.com)

## 它是什么、不是什么

| 是 | 不是 |
|---|---|
| 自托管的每日简报流水线：采集 → 按 profile 分析打分 → 过滤去重 → 补背景与社区讨论 → 生成排好序的简报 | 不是托管服务：要自己装、自己配 API key、自己跑（或挂 GitHub Actions 每日自动跑） |
| 筛选标准由你定：每个 profile 是一套可复用的编辑规则——收什么、留什么、怎么写 | 不是一个固定算法推所有人：同一条新闻在不同 profile 下分数和写法都不同 |
| 简报产物目前只出英文与中文（上游 README 自述） | 不是装上就出西语/葡语简报：要按本页模板另建西语/葡语 profile（见独门角度一节） |

## 四步起步卡

| 步 | 做什么 | 命令 / 文件 |
|---|---|---|
| 1 装 | 本地装（推荐）：克隆后用 uv 同步依赖；或走 Docker | `git clone https://github.com/Thysrael/Horizon.git` → `uv sync`（备选 `pip install -e .`）；Docker：`docker compose build`（要 OpenBB 财经源时构建参数带 `--build-arg EXTRAS=openbb`） |
| 2 配 | 先跑交互向导生成配置，或手改两个文件：`.env` 放真 key，`data/config.json` 放来源与规则 | 向导：`uv run horizon-wizard`（按你的兴趣如 "LLM inference" 生成 `data/config.json`）；手改：`cp .env.example .env` + `cp data/config.example.json data/config.json` |
| 3 跑 | 跑一期，产物落到 `data/summaries/` | 本地：`uv run horizon`；Docker：`docker compose run --rm horizon`；常用参数：`--hours N`（默认 24，只抓最近 N 小时）、`-d/--data-dir`、`-c/--config`、`-l/--log-level` |
| 4 自动化（可选） | 用上游给的 GitHub Actions 每日工作流模板定时跑 | 模板在上游仓里默认是禁用状态，改好自己的配置后把文件改名为 `daily-summary.yml` 才生效 |

最小手改配置长这样（字段名全部照上游 `data/config.example.json` 与 README 核对）：

```json
{
  "ai": { "provider": "openai", "model": "gpt-4", "api_key_env": "OPENAI_API_KEY" },
  "sources": {
    "rss": [
      { "name": "Simon Willison", "url": "https://simonwillison.net/atom/everything/", "profile": "tech-news" }
    ]
  },
  "processing": {
    "profiles_dir": "profiles",
    "default_profile": "tech-news",
    "profile_settings": { "tech-news": { "threshold": 7.0, "topic_dedup": true } }
  }
}
```

来源上的 `profile` 写死了就直接用那个 profile；不写或写 `"auto"` 是让 AI 在所有 profile 里挑；写成数组如 `["tech-news", "finance-news"]` 是把 AI 的挑选范围限定在这几个里。

## 十路来源一览表

上游 README 的 Supported Sources 表共 10 路，一行一路：

| 来源（config 键） | 抓什么 | 带评论吗 |
|---|---|---|
| Hacker News（`hackernews`） | 按分数排的热门故事 | 带，取前 N 条评论 |
| RSS / Atom（`rss`） | 任意 RSS 或 Atom 订阅源 | 不带 |
| Reddit（`reddit`） | 指定 subreddit + 指定用户的帖子 | 带，取前 N 条评论 |
| Telegram（`telegram`） | 公开频道消息 | 不带 |
| Twitter / X（`twitter`） | 用户时间线 + 关键词搜索，走 Apify | 带，取前 N 条回复 |
| GitHub（`github`） | 用户动态（user_events）与仓库发版（repo_releases） | 不带 |
| OpenBB（`openbb`） | 按自选股名单/数据商取财经公司新闻 | 不带 |
| OSS Insight（`ossinsight`） | 热门开源仓库趋势 | 不带 |
| GDELT（`gdelt`） | 按搜索词匹配的新闻 | 不带 |
| Google News（`google_news`） | 经 RSS 的新闻搜索 | 不带 |

## profile 定法卡

一个 profile 在上游是一个目录（`profiles/<名字>/`），里面四件：`profile.json`（id、name、display_names、enrichment 的 blocks 定义）、`match.md`（判断一条内容归不归这个栏目）、`analysis.md`（评分标准：目标 + 0–10 分档 + 评判指引）、`enrichment.md`（入选后写什么：摘要、背景、影响、社区讨论等块）。改栏目口味，多数时候只改这几份 Markdown，不用改 Python。

上游现成 profile 共 4 个（`profiles/` 目录实查）：

| profile | 看什么 | 入选后给你什么 |
|---|---|---|
| `tech-news` | 科技新闻：事件本身与影响 | 事件与背景，影响与社区讨论有用时才加 |
| `tech-blog` | 工程深文：背景、解法、能落地的东西 | 背景、解法与实用要点 |
| `ai-creator` | AI 创作者素材：选题角度 | 摘要，带时效性钩子与内容角度（有用时） |
| `finance-news` | 财经新闻（示例配置里 RSS 财经源与 Telegram 频道常用它） | 按财经口径打分与成稿（细节以该 profile 目录内文件为准） |

阈值与去重开关不在 profile 文件里，在 `data/config.json` 的 `processing.profile_settings` 里按 profile 名逐个设。示例配置的现成数值（照 `data/config.example.json` 原样抄录）：

| profile | threshold | topic_dedup |
|---|---|---|
| `tech-news` | 7.0 | true |
| `tech-blog` | 4.0 | false |
| `finance-news` | 7.0 | true |

读法：threshold 是入选线，分数低于它不进简报；topic_dedup 开了，同一话题的重复故事会在该 profile 内合并。tech-blog 阈值低、去重关，是因为深文数量少、每篇都值得单独看；新闻类阈值高、去重开，是怕同一事件刷屏。

## 简报配额卡

配额在 `data/config.json` 的 `digest` 段，作用点在 profile 过滤之后、补背景之前：

| 字段 | 干什么 |
|---|---|
| `digest.max_items` | 整份简报的条数上限（README 示例给 20；示例配置文件里默认是 null，即不限） |
| `digest.category_groups.<组>.limit` | 某个分类组最多占几条（README 示例：ai 组 5 条、finance 组 5 条） |
| `digest.category_groups.<组>.categories` | 这个组包含哪些分类；分类来自来源配置，如 `sources.rss[].category` |
| `digest.default_group` / `default_group_limit` | 没归进任何组的条目算哪一组、最多几条（README 示例 default_group 为 "other"、上限 3） |

三个字段都不写，就没有任何配额限制。先给 max_items 一个数，再给最容易刷屏的分类组设 limit，是防一个话题挤爆整份简报的最短路径。

## 简报发到哪

| 通道 | 说明 |
|---|---|
| GitHub Pages 每日站点 | 把生成的 Markdown 拷进 `docs/`，Pages 发成每天更新的简报站 |
| 邮件订阅 | 经 SMTP/IMAP 发给订阅者，并处理订阅/退订请求 |
| Webhook 通知 | 把成功/失败结果推到飞书/Lark、钉钉、Slack、Discord 或任意自定义 webhook |
| 微信通知 | 经 iLink Bot 推送（要扫码登录且你先发过消息；微信回复条数有限制，上游自述） |

另外两条路：命令行跑全流程，或让 AI 助手经上游的 MCP Server 分阶段调用；也可以装它的 Agent Skill 一行起步：`npx skills add Thysrael/Horizon --skill horizon -g`（要求 Node.js 22.20+）。

## 独门角度：让简报直接出西班牙语 / 葡萄牙语

上游的双语生成只覆盖英文与中文。要出西语/葡语简报，办法是新建一个西语/葡语 profile：profile 的 match / analysis / enrichment 三份提示词全部用目标语言写，模型打分、筛选、成稿就都按那个语言走，产物自然是母语简报。现成模板（可直接抄用）：

- 西语：[examples/es-profile.md](examples/es-profile.md)——`tech-news-es` 的 profile.json + 三份提示词的西语写法 + config 里对应的 profile_settings 与来源挂法。
- 葡语：[examples/pt-profile.md](examples/pt-profile.md)——`tech-news-pt` 同一套，葡语写法。

两个要点：第一，display_names 里给你的 profile 加上 `"es"` / `"pt"` 显示名（上游 tech-news 的 profile.json 里 display_names 目前只有 zh 一项，结构照它扩）；第二，阈值与去重仍在 config.json 的 `processing.profile_settings` 里按新 profile 名登记，向导生成后改此项即可，不写就不生效。

## 诚实标注区

- **api_key_env 填的是环境变量名，不是 key 本身**（上游 README 明说，最常见的配错点）：config 里写 `"api_key_env": "OPENAI_API_KEY"`，真 key 只放 `.env` 里那一行 `OPENAI_API_KEY=<你的 key>`。用 Gemini 时同理，变量名是 `GOOGLE_API_KEY`。另外，config.json 里任何字符串值都可以用 `${VAR_NAME}` 引用环境变量（私有 RSS 地址、webhook 地址等适用）。
- **X 来源有额外门槛**（上游 README 自述）：Twitter/X 走 Apify 抓取；`twitter` 扩展还另需 Playwright 浏览器与系统包，而当前 Dockerfile 不装这些——Docker 用户想用 X 来源，先本地装法跑通，或自己给镜像补 Playwright，别指望开箱即用。示例配置里 twitter 默认 `enabled: false`。
- **OpenBB 是可选扩展**：要财经源里的 OpenBB 那一路，先 `uv sync --extra openbb`；本机装不上带 wheel 的包时，上游给的手动法是 `uv pip install --only-binary=:all: openbb openbb-benzinga`。
- **0 个 release、没有版本锚点**（2026-11-05 上游仓页实测）：自托管请锁 commit——克隆后记下当前 commit（实测时主分支为 d7406f7），升级前先看差异，别裸追 main。
- **全文抽取已含在基础安装里**：RSS 全文抽取用的 trafilatura 在 base 里，不用另装；`uv sync --extra dev` 那个 dev 扩展是 pytest 等开发依赖，普通用户不用装。
- **势头口径**：12,848 ★ / 1,844 forks 为 2026-11-05 原仓页实测（证据 A）；fork 率约 14%，是拿回去自托管的信号（解读口径，证据 B）。

---

## English (summary)

Thysrael/Horizon (12,848 stars / 1,844 forks as of 2026-11-05, MIT, zero releases) is a self-hosted AI news radar. It collects from ten sources — Hacker News (top stories, with top comments), RSS/Atom, Reddit (subreddits and users, with comments), Telegram (public channels), Twitter/X (timelines and keyword search via Apify, with replies), GitHub (user events and repo releases), OpenBB (financial company news by watchlist), OSS Insight (trending repos), GDELT and Google News — then scores, filters and deduplicates items against per-topic **profiles**, enriches the survivors with background and community discussion, and emits one ranked Markdown briefing to GitHub Pages, email or webhooks.

Quick start in four steps: (1) install with `uv sync` (or Docker); (2) configure with the interactive wizard (`uv run horizon-wizard`, which generates `data/config.json`) or by hand-editing `.env` and `data/config.json`; (3) run one issue with `uv run horizon` (output lands in `data/summaries/`); (4) optionally automate it with the GitHub Actions daily workflow template (rename it to `daily-summary.yml` to enable). A profile is a directory under `profiles/` holding `profile.json` plus `match.md`, `analysis.md` and `enrichment.md` prompts; the repo ships four — `tech-news`, `tech-blog`, `ai-creator`, `finance-news`. Score thresholds and topic deduplication live in `processing.profile_settings` in config.json, not in the profile files (example values: tech-news 7.0/dedup on, tech-blog 4.0/off, finance-news 7.0/on). The `digest` section caps the briefing: `max_items` for the whole digest, per-category-group `limit`s, and a default group limit — all applied after profile filtering.

The angle of this cheatsheet: upstream briefings are generated only in English and Chinese. The `examples/` folder ships ready-to-copy Spanish and Portuguese profile templates (prompts written in Spanish/Portuguese), so ES/PT readers can get a native-language briefing. Honest notes: `api_key_env` takes the environment variable **name**, never the key itself (the real secret goes in `.env`); the X source runs through Apify and the `twitter` extra needs Playwright, which the current Docker image does not install; and with zero releases there is no version anchor — pin a commit when self-hosting.

---

## Español (guía rápida — traducción de estudio, pendiente de revisión por un hablante nativo)

Horizon de Thysrael (12.848 estrellas / 1.844 forks a 5 de noviembre de 2026, MIT, sin releases) es un radar de noticias con IA que alojas tú mismo. Reúne diez fuentes — Hacker News (historias destacadas, con comentarios), RSS/Atom, Reddit (subreddits y usuarios, con comentarios), Telegram (canales públicos), Twitter/X (cronologías y búsqueda por palabras clave vía Apify, con respuestas), GitHub (actividad de usuarios y releases), OpenBB (noticias financieras por lista de seguimiento), OSS Insight (repositorios en tendencia), GDELT y Google News —; después puntúa, filtra y deduplica cada pieza según **profiles** por tema, enriquece lo que queda con contexto y discusión de la comunidad, y genera un resumen diario en Markdown ordenado por relevancia, publicable en GitHub Pages, por correo o por webhook.

Arranque en cuatro pasos: (1) instala con `uv sync` (o con Docker); (2) configura con el asistente interactivo (`uv run horizon-wizard`, que genera `data/config.json`) o editando a mano `.env` y `data/config.json`; (3) genera un número con `uv run horizon` (la salida queda en `data/summaries/`); (4) si quieres, automatízalo con la plantilla diaria de GitHub Actions (renómbrala a `daily-summary.yml` para activarla). Un profile es una carpeta en `profiles/` con `profile.json` más los prompts `match.md`, `analysis.md` y `enrichment.md`; el repositorio trae cuatro: `tech-news`, `tech-blog`, `ai-creator` y `finance-news`. Los umbrales y la deduplicación por tema no van en el profile: van en `processing.profile_settings` dentro de config.json (valores de ejemplo: tech-news 7.0 con deduplicación, tech-blog 4.0 sin ella, finance-news 7.0 con ella). La sección `digest` pone los topes: `max_items` para todo el resumen, `limit` por grupo de categorías y un límite para el grupo por defecto.

El aporte propio de esta guía: los resúmenes oficiales solo salen en inglés y chino. En `examples/es-profile.md` tienes una plantilla en español lista para copiar (profile `tech-news-es` completo) para generar tu resumen diario directamente en español. **Notas honestas**: en `api_key_env` va el **nombre** de la variable de entorno, nunca la clave (la clave real va en `.env`); la fuente de X va por Apify y el extra `twitter` necesita Playwright, que la imagen Docker actual no incluye; y sin releases no hay versión de referencia: si lo alojas tú, fija un commit.

---

## Português (guia rápido — tradução de estudo, aguardando revisão de um falante nativo)

O Horizon, de Thysrael (12.848 estrelas / 1.844 forks em 5 de novembro de 2026, MIT, sem releases), é um radar de notícias com IA que você mesmo hospeda. Ele reúne dez fontes — Hacker News (histórias em destaque, com comentários), RSS/Atom, Reddit (subreddits e usuários, com comentários), Telegram (canais públicos), Twitter/X (linhas do tempo e busca por palavras-chave via Apify, com respostas), GitHub (atividade de usuários e releases), OpenBB (notícias financeiras por lista de acompanhamento), OSS Insight (repositórios em alta), GDELT e Google News —; depois pontua, filtra e deduplica cada item conforme **profiles** por tema, enriquece o que sobra com contexto e discussão da comunidade e gera um resumo diário em Markdown ordenado por relevância, publicável no GitHub Pages, por e-mail ou por webhook.

Começo em quatro passos: (1) instale com `uv sync` (ou com Docker); (2) configure com o assistente interativo (`uv run horizon-wizard`, que gera `data/config.json`) ou editando na mão `.env` e `data/config.json`; (3) gere uma edição com `uv run horizon` (a saída fica em `data/summaries/`); (4) se quiser, automatize com o modelo diário do GitHub Actions (renomeie para `daily-summary.yml` para ativar). Um profile é uma pasta em `profiles/` com `profile.json` mais os prompts `match.md`, `analysis.md` e `enrichment.md`; o repositório traz quatro: `tech-news`, `tech-blog`, `ai-creator` e `finance-news`. Os limites de pontuação e a deduplicação por tema não ficam no profile: ficam em `processing.profile_settings` dentro do config.json (valores de exemplo: tech-news 7.0 com deduplicação, tech-blog 4.0 sem, finance-news 7.0 com). A seção `digest` define os tetos: `max_items` para o resumo inteiro, `limit` por grupo de categorias e um limite para o grupo padrão.

A contribuição própria deste guia: os resumos oficiais só saem em inglês e chinês. Em `examples/pt-profile.md` há um modelo em português pronto para copiar (profile `tech-news-pt` completo) para gerar seu resumo diário direto em português. **Notas honestas**: em `api_key_env` vai o **nome** da variável de ambiente, nunca a chave (a chave de verdade vai no `.env`); a fonte do X passa pelo Apify e o extra `twitter` precisa do Playwright, que a imagem Docker atual não inclui; e sem releases não há versão de referência: se hospedar por conta própria, fixe um commit.

---

## 来源与声明

- 灵感来源 / Source / Fuente / Fonte: [Thysrael/Horizon](https://github.com/Thysrael/Horizon)
- 本仓是个人学习整理：内容用我自己的话总结自上游公开文档，不搬运原文；四步起步、十路来源、profile 结构与示例数值以 2026-11-05 的上游 README、`profiles/` 目录与 `data/config.example.json` 为准，上游迭代后请以官方文档为最终依据。西语、葡语 profile 模板为本仓原创补充，上游文档没有这部分。
- 西语、葡语部分为学习译稿，待母语校对。Las secciones en español y portugués son traducciones de estudio pendientes de revisión nativa.
- License: MIT © 2026 Guangyi Zhao

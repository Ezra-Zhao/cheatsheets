# 🛠️ Guía rápida: mattpocock/skills — skills de ingeniería para agentes de código (ES · PT)

Una sola página para usar los *skills* de **Matt Pocock**: qué skill resuelve qué problema, cómo se instala en tu agente y la lista completa de los 27 skills de la referencia, sin leer el repo entero.

**Autor:** Ezra-Zhao · Octubre 2026

Proyecto original: https://github.com/mattpocock/skills (más de 304.000 estrellas en octubre de 2026, licencia MIT)

> **Nota de autoría:** esta guía es una síntesis original, escrita por el autor a partir de su propio uso de la herramienta. No reproduce textos del proyecto original; si quieres el material completo, ve al repositorio enlazado.

---

Apoyo y más: [GitHub Sponsors](https://github.com/sponsors/Ezra-Zhao) · [Gumroad — plantillas y cuadernos que uso](https://ezraflow28.gumroad.com) · [Ko-fi](https://ko-fi.com/ezra777zhao)

## 🇪🇸 Español

### La idea en una línea

Son skills pequeños y combinables para agentes de código (Claude Code, Codex, Copilot, Gemini CLI y otros), pensados para programar de verdad — no *vibe coding* —: en vez de entregar el proceso entero a un framework, te dejan el control y atacan los cuatro fallos típicos de trabajar con agentes.

### Empieza por el problema: qué skill usar

| Tu problema | Skill | Qué hace, en una línea | Base (fuente) |
|---|---|---|---|
| El agente construye otra cosa: no entendió lo que querías | `/grill-me` | Te entrevista sin piedad sobre tu plan hasta cerrar cada rama del diseño, antes de escribir código | *The Pragmatic Programmer* (Thomas & Hunt) |
| El mismo problema, pero en un proyecto con código | `/grill-with-docs` | La entrevista anterior, y de paso construye el modelo de dominio: actualiza `GLOSSARY.md` y los ADR sobre la marcha | DDD (Eric Evans) |
| El agente habla demasiado: 20 palabras donde basta 1 | Lenguaje compartido (`GLOSSARY.md`) | Un glosario del proyecto con la jerga acordada; lo crea `/grill-with-docs` y lo mantiene `/domain-modeling`. Bonus: menos tokens por sesión | *Domain-Driven Design* (Eric Evans): el «lenguaje ubicuo» |
| Un mensaje no se entendió | `/wait-what` | El agente te lo repite con el contexto que te falta, en lenguaje claro y con el vocabulario de tu glosario | — |
| El código no funciona y no sabes por qué | `/tdd` | Bucle rojo-verde-refactor: primero el test que falla, luego el código que lo pasa, por rebanadas verticales | *The Pragmatic Programmer* (pasos pequeños, feedback rápido) |
| Un bug difícil o una regresión de rendimiento | `/diagnosing-bugs` | Bucle de diagnóstico con disciplina: montar un feedback que falle con el bug → minimizar → hipótesis → instrumentar → corregir → test de regresión | Práctica clásica de depuración |
| El proyecto se vuelve una bola de barro, imposible de cambiar | `/improve-codebase-architecture` | Escanea el código buscando dónde «profundizar» módulos, te entrega los candidatos en un informe HTML y los discute contigo uno a uno. Se recomienda pasarlo cada pocos días | *A Philosophy of Software Design* (Ousterhout): módulos profundos |
| Antes de escribir la especificación | `/to-spec` | Te pregunta qué módulos vas a tocar antes de convertir la conversación en una spec publicada en tu gestor de issues | Diseño antes que código |
| No sabes qué skill conviene | `/ask-matt` | Un enrutador: le cuentas tu situación y te dice qué skill o flujo encaja | — |

### Instalación: elige UNA vía por agente

| Agente | Comando | Notas |
|---|---|---|
| Claude Code | `claude plugin install mattpocock-skills@claude-plugins-official` | Vía plugin; se actualiza solo |
| Codex | `codex plugin marketplace add mattpocock/skills` y luego `codex plugin add mattpocock-skills@mattpocock` | Vía plugin; se actualiza al arrancar |
| GitHub Copilot (CLI y VS Code) | `copilot plugin marketplace add mattpocock/skills` y luego `copilot plugin install mattpocock-skills@mattpocock` | En VS Code también: **Chat: Install Plugin From Source** con la URL del repo. Para actualización automática, añade el marketplace a `extraKnownMarketplaces` en `~/.copilot/settings.json` |
| Gemini CLI | `gemini skills install https://github.com/mattpocock/skills.git --path skills/engineering` y lo mismo con `--path skills/productivity` | Sin plugin: actualización manual, repite ambos comandos |
| Cualquier otro (Cursor, OpenCode, Windsurf, Devin, Amp…) | `npx skills@latest add mattpocock/skills -a <agente>` | Copia archivos editables a tu proyecto (vía skills.sh); actualiza con `npx skills@latest update` y repite `add` para skills nuevos |

> ⚠️ **No dupliques:** plugin y copia de skills.sh a la vez en el mismo agente dejan cada skill instalado dos veces. Elige una vía y quédate con ella.

### Después de instalar: un paso obligatorio

Ejecuta **`/setup-matt-pocock-skills`** una vez por repositorio, antes que los demás skills de ingeniería. Te pregunta tres cosas: qué gestor de issues usas (GitHub, GitLab, archivos locales u otro), qué etiquetas usas al clasificar tickets (las usa `/triage`) y dónde guardar los documentos que se creen.

### La referencia completa: 27 skills

Dos tipos: **de usuario** (solo se ejecutan si los escribes tú; orquestan) y **de modelo** (el agente puede recurrir a ellos solo cuando la tarea encaja; guardan la disciplina reutilizable).

**Ingeniería — de usuario**

| Skill | Qué hace |
|---|---|
| `ask-matt` | Enrutador: qué skill o flujo encaja con tu situación |
| `grill-with-docs` | Entrevista de alineación que además construye el modelo de dominio y actualiza `GLOSSARY.md` y ADR |
| `triage` | Mueve issues por una máquina de estados de clasificación |
| `improve-codebase-architecture` | Busca oportunidades de profundizar módulos, informe visual, y discute contigo la que elijas |
| `setup-matt-pocock-skills` | Configuración inicial por repo (issues, etiquetas, documentos). Una vez por repo |
| `to-spec` | Convierte la conversación en una spec y la publica en el gestor de issues, sin entrevista nueva |
| `to-tickets` | Parte un plan o spec en tickets «bala trazadora», cada uno con sus dependencias de bloqueo |
| `implement` | Construye lo que dice una spec o unos tickets, con `/tdd` en las costuras acordadas y `/code-review` antes de confirmar |
| `implement-spec` | Implementa una spec entera en una rama de integración, con subagentes en paralelo sobre los tickets listos |
| `wayfinder` | Planifica un trabajo enorme (más de una sesión) como un mapa de tickets de decisión que se resuelven uno a uno |
| `retro` | Tras una sesión, sugiere mejoras para el entorno del agente (navegación, chequeos, normas, herramientas), de más grave a menos |

**Ingeniería — de modelo**

| Skill | Qué hace |
|---|---|
| `prototype` | Prototipo desechable para responder una pregunta de diseño: un HTML compartible o varias variantes de UI conmutables |
| `diagnosing-bugs` | Bucle disciplinado para bugs duros y regresiones de rendimiento |
| `research` | Investiga una pregunta en fuentes primarias de confianza y deja los hallazgos citados en un Markdown del repo |
| `tdd` | Desarrollo guiado por tests, rojo-verde-refactor, una rebanada vertical cada vez |
| `domain-modeling` | Construye y afila el modelo de dominio: contrasta términos con el glosario y actualiza `GLOSSARY.md` y ADR |
| `codebase-design` | La disciplina y el vocabulario de los módulos profundos: mucha conducta tras una interfaz pequeña |
| `code-review` | Revisión del diff en dos ejes en paralelo: **Normas** (¿sigue los estándares del repo?) y **Spec** (¿implementa fielmente el issue?) |
| `pr` | La forma de un buen cuerpo de PR: resumen visual mínimo, evidencia antes/después y aviso de peligro al fusionar (puerta de un sentido o de dos) |
| `wizard` | Genera un asistente interactivo en bash para pasos que solo puede hacer una persona (aprovisionar, secretos de CI, paneles de terceros) |

**Productividad — de usuario**

| Skill | Qué hace |
|---|---|
| `grill-me` | Entrevista sin piedad sobre un plan o diseño hasta resolver cada rama (uso general, no solo código) |
| `handoff` | Compacta la conversación en un documento de traspaso para que otro agente continúe el trabajo |
| `teach` | Te enseña un skill o concepto en varias sesiones, usando el directorio actual como espacio de aprendizaje con estado |
| `to-questionnaire` | Convierte una decisión que no puedes tomar solo en un cuestionario Markdown para la persona que sí puede responder |
| `wait-what` | Cuando un mensaje no aterriza: el agente lo replantea en lenguaje claro, con tu vocabulario del glosario |

**Productividad — de modelo**

| Skill | Qué hace |
|---|---|
| `grilling` | La primitiva de entrevista reutilizable que está detrás de `grill-me`, `grill-with-docs`, `triage`, `wayfinder` e `improve-codebase-architecture` |
| `writing-for-agents` | Cómo escribir documentos para agentes: skills, `AGENTS.md`/`CLAUDE.md` y cualquier doc al que un agente llegue por un puntero |

### Nota honesta

- El núcleo mantenido y de uso diario es **ingeniería + productividad** (los 27 de la referencia). El repo guarda además carpetas `in-progress`, `deprecated` y `misc`: antes de adoptar un skill de ahí, mira su estado.
- La metodología no es nueva ni pretende serlo: condensa libros clásicos — *The Pragmatic Programmer*, *Domain-Driven Design*, *Extreme Programming Explained* (Kent Beck) y *A Philosophy of Software Design* — en prácticas repetibles para agentes. Las citas y el crédito son de esos libros; los skills son la adaptación de Matt Pocock.
- `/improve-codebase-architecture` es una prospección, no un rescate: en un código viejo encontrará candidatos reales, pero no desenreda el barro por ti.

---

## 🇵🇹 Português

### A ideia em uma linha

São skills pequenos e combináveis para agentes de código (Claude Code, Codex, Copilot, Gemini CLI e outros), feitos para programar de verdade — nada de *vibe coding* —: em vez de entregar o processo inteiro a um framework, eles deixam o controle com você e atacam as quatro falhas típicas de trabalhar com agentes.

### Comece pelo problema: qual skill usar

| Seu problema | Skill | O que faz, em uma linha | Base (fonte) |
|---|---|---|---|
| O agente constrói outra coisa: não entendeu o que você queria | `/grill-me` | Entrevista você sem piedade sobre o plano até fechar cada ramo do desenho, antes de escrever código | *The Pragmatic Programmer* (Thomas & Hunt) |
| O mesmo problema, mas num projeto com código | `/grill-with-docs` | A entrevista anterior, e de quebra constrói o modelo de domínio: atualiza `GLOSSARY.md` e os ADRs no caminho | DDD (Eric Evans) |
| O agente fala demais: 20 palavras onde basta 1 | Linguagem compartilhada (`GLOSSARY.md`) | Um glossário do projeto com o jargão combinado; quem cria é o `/grill-with-docs` e quem mantém é o `/domain-modeling`. Bônus: menos tokens por sessão | *Domain-Driven Design* (Eric Evans): a «linguagem ubíqua» |
| Uma mensagem não foi entendida | `/wait-what` | O agente repete com o contexto que falta, em linguagem clara e com o vocabulário do seu glossário | — |
| O código não funciona e você não sabe por quê | `/tdd` | Laço vermelho-verde-refatorar: primeiro o teste que falha, depois o código que passa, em fatias verticais | *The Pragmatic Programmer* (passos pequenos, feedback rápido) |
| Um bug difícil ou uma regressão de desempenho | `/diagnosing-bugs` | Laço de diagnóstico com disciplina: montar um feedback que falhe com o bug → minimizar → hipótese → instrumentar → corrigir → teste de regressão | Prática clássica de depuração |
| O projeto vira uma bola de lama, impossível de mudar | `/improve-codebase-architecture` | Varre o código procurando onde «aprofundar» módulos, entrega os candidatos num relatório HTML e discute com você um a um. Recomenda-se rodar a cada poucos dias | *A Philosophy of Software Design* (Ousterhout): módulos profundos |
| Antes de escrever a especificação | `/to-spec` | Pergunta quais módulos você vai tocar antes de transformar a conversa numa spec publicada no seu gestor de issues | Desenho antes do código |
| Não sabe qual skill convém | `/ask-matt` | Um roteador: você conta a situação e ele diz qual skill ou fluxo encaixa | — |

### Instalação: escolha UMA via por agente

| Agente | Comando | Notas |
|---|---|---|
| Claude Code | `claude plugin install mattpocock-skills@claude-plugins-official` | Via plugin; atualiza sozinho |
| Codex | `codex plugin marketplace add mattpocock/skills` e depois `codex plugin add mattpocock-skills@mattpocock` | Via plugin; atualiza ao iniciar |
| GitHub Copilot (CLI e VS Code) | `copilot plugin marketplace add mattpocock/skills` e depois `copilot plugin install mattpocock-skills@mattpocock` | No VS Code também: **Chat: Install Plugin From Source** com a URL do repo. Para atualização automática, adicione o marketplace a `extraKnownMarketplaces` em `~/.copilot/settings.json` |
| Gemini CLI | `gemini skills install https://github.com/mattpocock/skills.git --path skills/engineering` e o mesmo com `--path skills/productivity` | Sem plugin: atualização manual, repita os dois comandos |
| Qualquer outro (Cursor, OpenCode, Windsurf, Devin, Amp…) | `npx skills@latest add mattpocock/skills -a <agente>` | Copia arquivos editáveis para o seu projeto (via skills.sh); atualize com `npx skills@latest update` e repita o `add` para skills novos |

> ⚠️ **Não duplique:** plugin e cópia do skills.sh ao mesmo tempo no mesmo agente deixam cada skill instalado duas vezes. Escolha uma via e fique com ela.

### Depois de instalar: um passo obrigatório

Rode **`/setup-matt-pocock-skills`** uma vez por repositório, antes dos demais skills de engenharia. Ele pergunta três coisas: qual gestor de issues você usa (GitHub, GitLab, arquivos locais ou outro), quais etiquetas usa ao classificar tickets (o `/triage` as usa) e onde guardar os documentos que forem criados.

### A referência completa: 27 skills

Dois tipos: **de usuário** (só rodam se você os digitar; orquestram) e **de modelo** (o agente pode recorrer a eles sozinho quando a tarefa encaixa; guardam a disciplina reutilizável).

**Engenharia — de usuário**

| Skill | O que faz |
|---|---|
| `ask-matt` | Roteador: qual skill ou fluxo encaixa na sua situação |
| `grill-with-docs` | Entrevista de alinhamento que também constrói o modelo de domínio e atualiza `GLOSSARY.md` e ADRs |
| `triage` | Move issues por uma máquina de estados de classificação |
| `improve-codebase-architecture` | Busca oportunidades de aprofundar módulos, relatório visual, e discute com você a que você escolher |
| `setup-matt-pocock-skills` | Configuração inicial por repo (issues, etiquetas, documentos). Uma vez por repo |
| `to-spec` | Transforma a conversa numa spec e a publica no gestor de issues, sem entrevista nova |
| `to-tickets` | Divide um plano ou spec em tickets «bala traçante», cada um com suas dependências de bloqueio |
| `implement` | Constrói o que diz uma spec ou uns tickets, com `/tdd` nas costuras combinadas e `/code-review` antes de confirmar |
| `implement-spec` | Implementa uma spec inteira num ramo de integração, com subagentes em paralelo sobre os tickets prontos |
| `wayfinder` | Planeja um trabalho enorme (mais de uma sessão) como um mapa de tickets de decisão resolvidos um a um |
| `retro` | Depois de uma sessão, sugere melhorias para o ambiente do agente (navegação, checagens, normas, ferramentas), da mais grave à menor |

**Engenharia — de modelo**

| Skill | O que faz |
|---|---|
| `prototype` | Protótipo descartável para responder uma pergunta de desenho: um HTML compartilhável ou várias variantes de UI comutáveis |
| `diagnosing-bugs` | Laço disciplinado para bugs duros e regressões de desempenho |
| `research` | Investiga uma pergunta em fontes primárias de confiança e deixa os achados citados num Markdown do repo |
| `tdd` | Desenvolvimento guiado por testes, vermelho-verde-refatorar, uma fatia vertical por vez |
| `domain-modeling` | Constrói e afia o modelo de domínio: confronta termos com o glossário e atualiza `GLOSSARY.md` e ADRs |
| `codebase-design` | A disciplina e o vocabulário dos módulos profundos: muito comportamento atrás de uma interface pequena |
| `code-review` | Revisão do diff em dois eixos em paralelo: **Normas** (segue os padrões do repo?) e **Spec** (implementa fielmente o issue?) |
| `pr` | A forma de um bom corpo de PR: resumo visual mínimo, evidência antes/depois e aviso de perigo ao fundir (porta de um sentido ou de dois) |
| `wizard` | Gera um assistente interativo em bash para passos que só uma pessoa pode fazer (provisionar, segredos de CI, painéis de terceiros) |

**Produtividade — de usuário**

| Skill | O que faz |
|---|---|
| `grill-me` | Entrevista sem piedade sobre um plano ou desenho até resolver cada ramo (uso geral, não só código) |
| `handoff` | Compacta a conversa num documento de passagem para outro agente continuar o trabalho |
| `teach` | Ensina um skill ou conceito em várias sessões, usando o diretório atual como espaço de aprendizagem com estado |
| `to-questionnaire` | Transforma uma decisão que você não pode tomar sozinho num questionário Markdown para a pessoa que pode responder |
| `wait-what` | Quando uma mensagem não aterrissa: o agente a reformula em linguagem clara, com o vocabulário do seu glossário |

**Produtividade — de modelo**

| Skill | O que faz |
|---|---|
| `grilling` | A primitiva de entrevista reutilizável por trás de `grill-me`, `grill-with-docs`, `triage`, `wayfinder` e `improve-codebase-architecture` |
| `writing-for-agents` | Como escrever documentos para agentes: skills, `AGENTS.md`/`CLAUDE.md` e qualquer doc ao qual um agente chegue por um ponteiro |

### Nota honesta

- O núcleo mantido e de uso diário é **engenharia + produtividade** (os 27 da referência). O repo guarda ainda as pastas `in-progress`, `deprecated` e `misc`: antes de adotar um skill de lá, veja o estado dele.
- A metodologia não é nova nem pretende ser: condensa livros clássicos — *The Pragmatic Programmer*, *Domain-Driven Design*, *Extreme Programming Explained* (Kent Beck) e *A Philosophy of Software Design* — em práticas repetíveis para agentes. As citações e o crédito são desses livros; os skills são a adaptação de Matt Pocock.
- `/improve-codebase-architecture` é uma prospecção, não um resgate: em código antigo ele encontra candidatos reais, mas não desata a lama por você.

---

## 🇬🇧 English summary

One-page cheat sheet (Spanish + Portuguese) for **mattpocock/skills** (304k+ stars, MIT): small, composable agent skills for real engineering — not vibe coding. The sheet maps the four classic agent failure modes to the skill that fixes each (misalignment → `/grill-me`, `/grill-with-docs`; verbosity → shared language in `GLOSSARY.md`; broken code → `/tdd`, `/diagnosing-bugs`; ball of mud → `/improve-codebase-architecture`, deep modules), gives the five install routes in one line each (Claude Code / Codex / Copilot plugins, Gemini CLI, `npx skills` for any other agent — pick one per agent, never both), the one-time `/setup-matt-pocock-skills` step, and the full 27-skill reference (Engineering + Productivity, user-invoked vs model-invoked) with the classic sources credited (Pragmatic Programmer, DDD, XP, A Philosophy of Software Design). Original synthesis by the author; no text from the original project is reproduced.

**Author:** Ezra-Zhao · October 2026 · MIT License

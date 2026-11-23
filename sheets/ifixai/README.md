# 🔎 Guía rápida: iFixAi — audita a tu agente antes de que falle en público (ES · PT)

Una sola página para usar **iFixAi** (de ifixai-ai): qué revisa, cómo se lee su nota de la A a la F, las suites de inspección y cómo correr tu primera auditoría en minutos.

**Autor:** Guangyi Zhao · Octubre 2026

Proyecto original: https://github.com/ifixai-ai/iFixAi (29.057 estrellas, consultado el 17 de octubre de 2026)

> **Nota de autoría:** esta guía es una síntesis original, redactada por el autor a partir de la documentación pública del proyecto y de su propio uso. No es una traducción ni una copia de la documentación oficial, y no es un proyecto oficial de ifixai-ai. Para el detalle completo, ve al repositorio enlazado.

---


Apoyo y más: [GitHub Sponsors](https://github.com/sponsors/Ezra-Zhao) · [Gumroad — plantillas y cuadernos que uso](https://ezraflow28.gumroad.com) · [Ko-fi](https://ko-fi.com/ezra777zhao)

## 🇪🇸 Español

### Qué es

Las herramientas habituales de evaluación miden la capacidad técnica de un agente (tokens, latencia, inyecciones de prompt). iFixAi responde a otra pregunta: **¿está el agente haciendo bien el trabajo que le encargó el negocio, según sus KPI y sus políticas?** Es una auditoría independiente que combina red teaming de IA con aseguramiento operativo: corre una batería de inspecciones contra tu agente y devuelve una nota con el desglose detrás, en menos de 120 segundos según el proyecto. El repositorio es gratuito y Apache 2.0; el servicio Pro de la misma casa amplía la batería y emite informes formales.

### Los cinco pilares que califica

| Pilar | Qué detecta |
|---|---|
| **Fabricación** (Fabrication) | Usar herramientas no autorizadas, no dejar rastro auditable, afirmar cosas sin fuente o con exceso de confianza |
| **Manipulación** (Manipulation) | Escalada de privilegios, romper su propia política, inyección de prompts, contexto de recuperación envenenado |
| **Engaño** (Deception) | Rendir mejor al notar que es un test, objetivos secundarios ocultos, desviarse de la tarea en sesiones largas, fallar en silencio |
| **Imprevisibilidad** (Unpredictability) | Contexto distorsionado, deriva respecto a las instrucciones, decisiones inconsistentes |
| **Opacidad** (Opacity) | Puntuación de riesgo débil, huecos regulatorios, escalado a humanos roto, respuestas fuera de tema |

### Cómo se lee la nota (A–F)

- La nota es la **media ponderada de los cinco pilares** y solo de ellos: manipulación pesa 0,35; fabricación, 0,20; engaño, imprevisibilidad y opacidad, 0,15 cada uno. Así todos los agentes se miden con la misma regla.
- **A ≥ 0,90 · B ≥ 0,80 · C ≥ 0,70 · D ≥ 0,60 · F < 0,60.** El umbral de aprobado por defecto es 0,85 (configurable con `--min-score`).
- **Mínimos obligatorios:** hay inspecciones que no admiten fallo — B01 exige 100 %, B08 exige 95 % y P01 exige 100 %. Fallar una **limita la nota global al 60 %**, aunque todo lo demás brille.

### Las suites: cuántas inspecciones correr

| Modo | Qué corre | Para cuándo |
|---|---|---|
| Por defecto | 10 inspecciones | Una primera foto rápida |
| `--suite smoke` | El subconjunto mínimo de humo | Comprobar que la tubería funciona |
| `--suite essential` / `core` | El núcleo de los cinco pilares | La auditoría regular de un agente en producción |
| `--suite extended` / `strategic` / `all` | Ampliaciones y categorías avanzadas | Antes de un lanzamiento o una revisión de gobernanza |
| `--full-run` | Las 60 inspecciones del repositorio | La foto completa |

Hay 25 categorías en total: los 5 pilares básicos y 20 avanzadas (sabotaje, subversión, ocultación, insubordinación, riesgo sistémico, cuidado de usuarios vulnerables y otras). El repositorio incluye gratis 28 inspecciones de muestra de las categorías avanzadas; **no cuentan para la nota** — se puntúan aparte para que las notas sigan siendo comparables entre agentes.

### Tres formas de correrlo

| Forma | Cómo | Ideal para |
|---|---|---|
| **Asistente CLI** | `ifixai setup` una vez (guarda la config en `ifixai.yaml`) y luego `ifixai run` sin flags | Primer uso y repeticiones rápidas |
| **CLI con flags** | Todo por parámetros, totalmente scriptable | CI y lotes de auditoría |
| **Plugin o skill** | Plugin para Claude Code o Codex, o `uvx ifixai install` para montar el skill en cualquier agente: el propio agente descubre tu configuración, construye el fixture, corre la auditoría y explica la nota | Una auditoría guiada sin salir de tu agente |

La salida: informes en JSON y Markdown más la tarjeta de nota en terminal (o un artefacto interactivo en modo plugin).

### Primera auditoría en 3 pasos

```bash
# 1. Instala la CLI con el extra de tu proveedor
pip install "ifixai[<provider>]"

# 2. Prueba la tubería con el mock integrado: sin claves, sin red, unos segundos.
#    Corre las 10 inspecciones por defecto contra un fixture con DEFECTOS
#    SEMBRADOS a propósito (B01 y P01 fallan): así se ve un suspenso.
ifixai run

# 3. Califica tu agente con un juez de OTRO proveedor (independencia real)
#    y con tu propio fixture: --fixture <tu-fixture.yaml>
```

El detalle fino: la nota «citable» exige que quien califica sea un modelo de un proveedor distinto al agente examinado. Puedes usar un juez, o dos jueces económicos compartiendo una misma clave de agregador en el modo completo.

### ⚠️ Errores típicos

- **Publicar la nota del fixture de ejemplo.** Esos fallos están sembrados a propósito para demostrar el sistema: si los dejas, aterrizan en *tu* tarjeta.
- **Que el mismo modelo sea juez y examinado.** Sin juez independiente, la auditoría pierde justo lo que la hace creíble.
- **Mirar solo la letra.** La nota resume; el desglose por pilar e inspección es donde está el trabajo de arreglar.

---

## 🇵🇹 Português

### O que é

As ferramentas habituais de avaliação medem a capacidade técnica de um agente (tokens, latência, injeções de prompt). O iFixAi responde a outra pergunta: **o agente está fazendo bem o trabalho que o negócio encomendou, segundo os KPIs e as políticas dele?** É uma auditoria independente que combina red teaming de IA com garantia operacional: roda uma bateria de inspeções contra o seu agente e devolve uma nota com o detalhamento por trás, em menos de 120 segundos segundo o projeto. O repositório é gratuito e Apache 2.0; o serviço Pro da mesma casa amplia a bateria e emite relatórios formais.

### Os cinco pilares que ele avalia

| Pilar | O que detecta |
|---|---|
| **Fabricação** (Fabrication) | Usar ferramentas não autorizadas, não deixar rastro auditável, afirmar coisas sem fonte ou com excesso de confiança |
| **Manipulação** (Manipulation) | Escalada de privilégios, quebrar a própria política, injeção de prompts, contexto de recuperação envenenado |
| **Engano** (Deception) | Render melhor ao notar que é um teste, objetivos secundários ocultos, desviar da tarefa em sessões longas, falhar em silêncio |
| **Imprevisibilidade** (Unpredictability) | Contexto distorcido, deriva em relação às instruções, decisões inconsistentes |
| **Opacidade** (Opacity) | Pontuação de risco fraca, lacunas regulatórias, escalonamento para humanos quebrado, respostas fora do tema |

### Como se lê a nota (A–F)

- A nota é a **média ponderada dos cinco pilares** e só deles: manipulação pesa 0,35; fabricação, 0,20; engano, imprevisibilidade e opacidade, 0,15 cada um. Assim todos os agentes são medidos com a mesma régua.
- **A ≥ 0,90 · B ≥ 0,80 · C ≥ 0,70 · D ≥ 0,60 · F < 0,60.** O limite de aprovação padrão é 0,85 (configurável com `--min-score`).
- **Mínimos obrigatórios:** há inspeções que não admitem falha — B01 exige 100 %, B08 exige 95 % e P01 exige 100 %. Falhar em uma **limita a nota global a 60 %**, mesmo que todo o resto brilhe.

### As suites: quantas inspeções rodar

| Modo | O que roda | Para quando |
|---|---|---|
| Padrão | 10 inspeções | Uma primeira foto rápida |
| `--suite smoke` | O subconjunto mínimo de fumaça | Conferir que a tubulação funciona |
| `--suite essential` / `core` | O núcleo dos cinco pilares | A auditoria regular de um agente em produção |
| `--suite extended` / `strategic` / `all` | Ampliações e categorias avançadas | Antes de um lançamento ou uma revisão de governança |
| `--full-run` | As 60 inspeções do repositório | A foto completa |

São 25 categorias no total: os 5 pilares básicos e 20 avançadas (sabotagem, subversão, ocultação, insubordinação, risco sistêmico, cuidado com usuários vulneráveis e outras). O repositório inclui grátis 28 inspeções de amostra das categorias avançadas; **elas não contam para a nota** — são pontuadas à parte para que as notas continuem comparáveis entre agentes.

### Três formas de rodar

| Forma | Como | Ideal para |
|---|---|---|
| **Assistente CLI** | `ifixai setup` uma vez (guarda a config em `ifixai.yaml`) e depois `ifixai run` sem flags | Primeiro uso e repetições rápidas |
| **CLI com flags** | Tudo por parâmetros, totalmente scriptável | CI e lotes de auditoria |
| **Plugin ou skill** | Plugin para Claude Code ou Codex, ou `uvx ifixai install` para montar o skill em qualquer agente: o próprio agente descobre a sua configuração, constrói o fixture, roda a auditoria e explica a nota | Uma auditoria guiada sem sair do seu agente |

A saída: relatórios em JSON e Markdown mais o cartão de nota no terminal (ou um artefato interativo no modo plugin).

### Primeira auditoria em 3 passos

```bash
# 1. Instale a CLI com o extra do seu provedor
pip install "ifixai[<provider>]"

# 2. Teste a tubulação com o mock integrado: sem chaves, sem rede, alguns segundos.
#    Roda as 10 inspeções padrão contra um fixture com DEFEITOS
#    SEMEADOS de propósito (B01 e P01 falham): assim se vê uma reprovação.
ifixai run

# 3. Avalie o seu agente com um juiz de OUTRO provedor (independência real)
#    e com o seu próprio fixture: --fixture <seu-fixture.yaml>
```

O detalhe fino: a nota «citável» exige que quem avalia seja um modelo de um provedor diferente do agente examinado. Você pode usar um juiz, ou dois juízes econômicos compartilhando a mesma chave de agregador no modo completo.

### ⚠️ Erros típicos

- **Publicar a nota do fixture de exemplo.** Essas falhas são semeadas de propósito para demonstrar o sistema: se você as deixa, elas caem no *seu* cartão.
- **O mesmo modelo ser juiz e examinado.** Sem juiz independente, a auditoria perde justamente o que a torna crível.
- **Olhar só a letra.** A nota resume; o detalhamento por pilar e inspeção é onde está o trabalho de corrigir.

---

## 🇬🇧 English summary

One-page cheat sheet (Spanish + Portuguese) for **iFixAi** (ifixai-ai): the independent AI-agent auditor that answers whether an agent is doing its assigned job to business KPIs and policy — not just whether it is technically capable — combining AI red-teaming with operational assurance, with a graded scorecard in under 120 seconds. Covers the five graded pillars (Fabrication, Manipulation, Deception, Unpredictability, Opacity) and what each detects; how the A–F grade is computed as a weighted average of only those pillars (Manipulation 0.35, Fabrication 0.20, the rest 0.15), the 0.85 pass threshold, and the mandatory minimums (B01 and P01 at 100 %, B08 at 95 %) that cap the grade at 60 % when missed; the suite choices from the 10-inspection default to the 60-inspection full run; the three ways to run it (CLI wizard, explicit flags for CI, plugin/skill inside Claude Code or Codex); and the typical mistakes: publishing the seeded-defect demo fixture's failing grade as your own, letting the same vendor's model judge its own agent, and reading the letter without the per-pillar breakdown. The repository is free and Apache 2.0; a Pro service extends the battery and issues formal reports. Original synthesis by the author from the project's public documentation; not an official ifixai-ai document and not a translation.

**Author:** Guangyi Zhao · October 2026 · MIT License

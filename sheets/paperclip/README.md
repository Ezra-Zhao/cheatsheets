# 📎 Guía rápida: Paperclip — gestiona una empresa de agentes (ES · PT)

Una sola página para usar **Paperclip** (de paperclipai): qué es, cómo se pone en marcha, el flujo de trabajo en tres pasos, sus cuatro pilares y en qué se diferencia de hablar con un solo agente en un chat.

**Autor:** Guangyi Zhao · Octubre 2026

Proyecto original: https://github.com/paperclipai/paperclip (103.454 estrellas, consultado el 17 de octubre de 2026)

> **Nota de autoría:** esta guía es una síntesis original, redactada por el autor a partir de la documentación pública del proyecto y de su propio uso. No es una traducción ni una copia de la documentación oficial, y no es un proyecto oficial de paperclipai. Para el detalle completo, ve al repositorio enlazado.

---


Apoyo y más: [GitHub Sponsors](https://github.com/sponsors/Ezra-Zhao) · [Gumroad — plantillas y cuadernos que uso](https://ezraflow28.gumroad.com) · [Ko-fi](https://ko-fi.com/ezra777zhao)

## 🇪🇸 Español

### Qué es

Paperclip es la capa de orquestación open source para equipos de agentes de IA: si un agente suelto es un *empleado*, Paperclip es la *empresa*. Es un servidor Node.js con una interfaz React que parece un gestor de tareas, pero por debajo lleva organigramas, presupuestos, gobernanza y alineación con metas. Tú aportas los agentes que ya usas, les asignas objetivos y sigues el trabajo y el coste desde un solo panel, eligiendo modelo y arnés por agente y manteniendo tareas, skills, permisos e historial en un mismo sitio.

### El flujo en tres pasos

| Paso | Qué haces | Ejemplo |
|---|---|---|
| 1. Define la meta | Escribes el objetivo de negocio, no la lista de prompts | «Llevar esta app de notas a 1 M$ de MRR» |
| 2. Contrata al equipo | Creas los roles (CEO, CTO, ingenieros, diseño, marketing) y conectas el agente que quieras en cada puesto, de cualquier proveedor | Un Claude Code como CTO, un Cursor como ingeniero |
| 3. Aprueba y ejecuta | Revisas la estrategia, fijas presupuestos y das el «vamos»; después monitorizas desde el panel y entras solo cuando hace falta | Compuertas de aprobación antes de pasos sensibles |

### Los cuatro pilares

| Pilar | Qué cubre |
|---|---|
| **Gestor de tareas agéntico** | Declaras la intención, los agentes trabajan y tú verificas: tareas, aprobaciones y compuertas de revisión, rutinas auditables, verificación con diffs, capturas y tests |
| **Organigrama para agentes** | Roles, permisos y límites para humanos y agentes mezclados: quién puede hacer qué, secretos con alcance y fronteras de la empresa |
| **Entrenamiento de empleados IA** | Skill Studio y skills compartidas de toda la organización, evaluaciones y ejecuciones de prueba guardadas, métricas de calidad y revisiones de desempeño de cada agente |
| **Agentic OS** | La infraestructura: runtime entre proveedores (cualquier modelo, cualquier agente), sandboxing, integraciones y servidores MCP, SSO, RBAC y controles de coste |

Los agentes no están «siempre despiertos»: funcionan por **latidos** (heartbeats) — se despiertan con trabajo asignado, mensajes de seguimiento o el horario que configures, y la delegación fluye arriba y abajo del organigrama.

### Con qué agentes trabaja

OpenClaw, Claude Code, Codex, Cursor (+ Cloud), Gemini CLI, OpenCode, Pi, Hermes (+ Gateway), Grok Build y Kimi Code, además de procesos personalizados, endpoints HTTP y paquetes de adaptadores externos.

### Instalación

Open source y autoalojado, sin cuenta de Paperclip. Con **Node.js 24.11 o más nuevo**:

```bash
npx paperclipai@latest onboard --yes
```

La configuración y los datos quedan en local. También puedes pedirle a tu propio agente que lo instale siguiendo la guía oficial de instalación enlazada en el repositorio.

### Esto NO es Paperclip

- **No es un chat con un agente.** Si tu trabajo es conversar con un solo bot, no necesitas una empresa encima.
- **No es un framework para construir agentes**: es la capa para gestionarlos cuando ya tienes varios.

### ⚠️ Errores típicos

- **Gestionar prompts en vez de metas.** Paperclip rinde cuando declaras el objetivo y dejas que el equipo lo descomponga; si bajas a dictar cada paso, vuelves al chat de siempre con más pantallas.
- **Presupuestos sin límites.** El control de costes existe, pero hay que fijarlo por agente y por proyecto antes de darle al «vamos».
- **Saltarse las compuertas de aprobación.** Son el mecanismo para que un equipo autónomo 24/7 siga siendo auditable: actívalas en todo paso con efectos externos.
- **Equipo sin roles claros.** Un organigrama difuso produce agentes que se pisan; define responsabilidades y delegación como lo harías con personas.

---

## 🇵🇹 Português

### O que é

O Paperclip é a camada de orquestração open source para equipes de agentes de IA: se um agente solto é um *funcionário*, o Paperclip é a *empresa*. É um servidor Node.js com uma interface React que parece um gerenciador de tarefas, mas por baixo carrega organogramas, orçamentos, governança e alinhamento com metas. Você traz os agentes que já usa, atribui objetivos e acompanha o trabalho e o custo num único painel, escolhendo modelo e harness por agente e mantendo tarefas, skills, permissões e histórico num só lugar.

### O fluxo em três passos

| Passo | O que você faz | Exemplo |
|---|---|---|
| 1. Defina a meta | Você escreve o objetivo de negócio, não a lista de prompts | «Levar este app de notas a US$ 1 mi de MRR» |
| 2. Contrate a equipe | Cria os papéis (CEO, CTO, engenheiros, design, marketing) e conecta o agente que quiser em cada posto, de qualquer fornecedor | Um Claude Code como CTO, um Cursor como engenheiro |
| 3. Aprove e execute | Revisa a estratégia, define orçamentos e dá o «vamos»; depois monitora pelo painel e entra só quando precisa | Portões de aprovação antes de passos sensíveis |

### Os quatro pilares

| Pilar | O que cobre |
|---|---|
| **Gerenciador de tarefas agêntico** | Você declara a intenção, os agentes trabalham e você verifica: tarefas, aprovações e portões de revisão, rotinas auditáveis, verificação com diffs, capturas e testes |
| **Organograma para agentes** | Papéis, permissões e limites para humanos e agentes misturados: quem pode fazer o quê, segredos com escopo e fronteiras da empresa |
| **Treinamento de funcionários IA** | Skill Studio e skills compartilhadas de toda a organização, avaliações e execuções de teste salvas, métricas de qualidade e revisões de desempenho de cada agente |
| **Agentic OS** | A infraestrutura: runtime entre fornecedores (qualquer modelo, qualquer agente), sandboxing, integrações e servidores MCP, SSO, RBAC e controles de custo |

Os agentes não ficam «sempre acordados»: funcionam por **batimentos** (heartbeats) — acordam com trabalho atribuído, mensagens de acompanhamento ou o horário que você configurar, e a delegação flui para cima e para baixo no organograma.

### Com quais agentes trabalha

OpenClaw, Claude Code, Codex, Cursor (+ Cloud), Gemini CLI, OpenCode, Pi, Hermes (+ Gateway), Grok Build e Kimi Code, além de processos personalizados, endpoints HTTP e pacotes de adaptadores externos.

### Instalação

Open source e auto-hospedado, sem conta do Paperclip. Com **Node.js 24.11 ou mais novo**:

```bash
npx paperclipai@latest onboard --yes
```

A configuração e os dados ficam locais. Você também pode pedir ao seu próprio agente que instale seguindo o guia oficial de instalação linkado no repositório.

### Isto NÃO é o Paperclip

- **Não é um chat com um agente.** Se o seu trabalho é conversar com um único bot, você não precisa de uma empresa por cima.
- **Não é um framework para construir agentes**: é a camada para gerenciá-los quando você já tem vários.

### ⚠️ Erros típicos

- **Gerenciar prompts em vez de metas.** O Paperclip rende quando você declara o objetivo e deixa a equipe decompô-lo; se você desce a ditar cada passo, volta ao chat de sempre com mais telas.
- **Orçamentos sem limites.** O controle de custos existe, mas precisa ser definido por agente e por projeto antes de dar o «vamos».
- **Pular os portões de aprovação.** São o mecanismo para uma equipe autônoma 24/7 continuar auditável: ative em todo passo com efeitos externos.
- **Equipe sem papéis claros.** Um organograma difuso produz agentes que se atropelam; defina responsabilidades e delegação como faria com pessoas.

---

## 🇬🇧 English summary

One-page cheat sheet (Spanish + Portuguese) for **Paperclip** (paperclipai): open-source orchestration for teams of AI agents — if a single agent is an employee, Paperclip is the company. A Node.js server with a React UI that looks like a task manager but carries org charts, budgets, governance and goal alignment underneath. Covers the three-step flow (define the goal, hire the team with roles like CEO/CTO/engineers using any agent from any provider, approve strategy and budgets, then monitor), the four pillars (agentic task manager, org chart for agents, agent employee training, agentic OS), heartbeat-based agent wakeups, the supported agents (OpenClaw, Claude Code, Codex, Cursor, Gemini CLI, OpenCode, Pi, Hermes, Grok Build, Kimi Code), the one-command self-hosted install, what Paperclip is not, and the typical mistakes: managing prompts instead of goals, uncapped budgets, skipped approval gates, and fuzzy roles. Original synthesis by the author from the project's public documentation; not an official paperclipai document and not a translation.

**Author:** Guangyi Zhao · October 2026 · MIT License

# 🎬 HyperFrames — guia rápido (Português)

> Comandos verificados com o README de [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) (2026-10-12).
> O que é: você escreve HTML e recebe um vídeo renderizado. Um framework open-source que transforma HTML, CSS, mídias e animações "seekable" em MP4 determinísticos: mesma entrada, mesma saída, sempre.

**Requisitos:** Node.js 22+ e FFmpeg.

---

## 0. Instalação

Dois caminhos: deixar um agente de código com IA conduzir (o caminho pensado pelo projeto) ou usar a CLI você mesmo.

**Plugin para o Claude Code:**

```bash
claude plugin marketplace add heygen-com/hyperframes
claude plugin install hyperframes@hyperframes
```

Depois chame `/hyperframes:hyperframes` no agente. O plugin traz guias também para Copilot, VS Code, Cursor e Gemini CLI.

**Skills avulsas (qualquer agente, OpenCode incluso):**

```bash
npx skills add heygen-com/hyperframes                 # seletor interativo: escolha o grupo Core Skills
npx skills add heygen-com/hyperframes --all            # as 21 skills publicadas, sem seletor
npx skills add heygen-com/hyperframes --skill figma    # uma skill só (nome sem barra)
npx hyperframes skills update                          # sem interação: instala/atualiza só o conjunto core
```

O conjunto core basta: o roteador `/hyperframes` instala cada fluxo de criação sob demanda.

---

## 1. Primeiro vídeo com a CLI

```bash
npx hyperframes init my-video
cd my-video
npx hyperframes preview      # prévia no navegador com recarga ao vivo
npx hyperframes render       # renderiza para MP4
```

Sem etapa de build: a composição é um `index.html` que toca do jeito que está. A CLI também tem `lint`, `check`, `snapshot`, `publish` e `doctor`.

---

## 2. As 21 skills, por caso de uso

Contadas na pasta `skills/` do repo: 21. Todo pedido começa pelo roteador:

| Skill | Quando usar |
|---|---|
| `/hyperframes` | **Leia primeiro.** Qualquer "faz um vídeo / uma apresentação / uma animação pra mim". Confirma o pedido e encaminha para o fluxo certo abaixo. |

**Fluxos de criação** (o roteador instala sob demanda):

| Skill | Caso de uso |
|---|---|
| `/product-launch-video` | Demos de produto e vídeos de lançamento a partir da URL de um site, um brief ou um roteiro; tours do site e clipes sociais (ponto ideal 30–90 s, até ~3 min) |
| `/faceless-explainer` | Explicar um tema a partir de texto puro; todo o visual é gerado (tipografia, diagramas, data-viz) |
| `/pr-to-video` | Um pull request do GitHub virando vídeo de changelog ou apresentação de feature (lê o PR pela CLI `gh`) |
| `/talking-head-recut` | Podcast para vídeo: um vídeo existente de entrevista ou talking-head ganha letterings, destaques de dados, títulos cinéticos, citações e PiP |
| `/embedded-captions` | Legendas embutidas em um vídeo talking-head já gravado; a filmagem não é tocada |
| `/motion-graphics` | Peças curtas sem narração (menos de ~10 s): tipografia cinética, um dado ou gráfico entrando com impacto, logo sting, manchete animada — é aqui que moram as animações rápidas de dados/gráficos e os clipes verticais para redes. MP4 ou overlay transparente |
| `/music-to-video` | Uma faixa de música vira vídeo sincronizado com a batida: lyric video, slideshow ou promo cinética |
| `/slideshow` | Pitch decks e apresentações como deck navegável (não é um vídeo renderizado) |
| `/general-video` | Todo o resto: peças com várias cenas, brand reels, cartões de título, loops |
| `/remotion-to-hyperframes` | Migrar uma composição existente do Remotion (React) para HTML do HyperFrames |

**Skills de domínio** (camadas atômicas que os fluxos compõem):

| Skill | O que cobre |
|---|---|
| `/hyperframes-core` | O contrato de composição: atributos `data-*` de tempo, `class="clip"`, trilhas, subcomposições, regras de determinismo |
| `/hyperframes-animation` | Regras de movimento, plantas de cena, transições; adaptadores para GSAP, Lottie, Three.js, Anime.js, CSS, WAAPI |
| `/hyperframes-keyframes` | Keyframes seguros para seek em vários runtimes, mais o diagnóstico `hyperframes keyframes` |
| `/hyperframes-creative` | Direção criativa: `frame.md` / `design.md`, paletas, tipografia, narração, planejamento de beats |
| `/hyperframes-cli` | O ciclo da CLI, mais render na nuvem da HeyGen (`cloud render`) e AWS Lambda (`lambda deploy / render / progress`) |
| `/hyperframes-audio` | Mixar o áudio já colocado na composição: espaço para a voz, cadeia EQ/compressor/limitador, automação, buses de submix |
| `/hyperframes-registry` | Buscar e conectar blocos e componentes do catálogo com `hyperframes catalog` / `hyperframes add` |
| `/hyperframes-studio` | A superfície do editor Studio no navegador |
| `/media-use` | Suprimento de mídia: BGM, SFX, imagens, voz, legendas, remoção de fundo — tudo resolvido em arquivos locais |
| `/figma` | Importar assets, tokens e storyboards do Figma para uma composição |

---

## 3. Três fluxos para começar

**1. Intro de produto, rota do agente.** Instale as skills e peça ao roteador:

> Com `/hyperframes`, faz uma intro de 10 segundos para o meu produto: título surgindo em fade sobre um vídeo de fundo e música suave por baixo.

**2. Notas de versão em vídeo.** Aponte o fluxo de PR para um pull request:

> `/pr-to-video` — transforma `owner/repo#123` em um vídeo de changelog de 45 segundos, com narração e legendas.

**3. Clipe de podcast, sem agente.** Crie o projeto na mão e vista uma entrevista gravada:

```bash
npx hyperframes init podcast-clip
# coloque seu arquivo talking-head, adicione overlays com /talking-head-recut,
# ou embuta legendas com /embedded-captions
npx hyperframes preview
npx hyperframes render
```

---

## 4. O contrato de composição em 10 linhas

Uma composição é uma árvore de elementos HTML. Os tempos moram nos atributos `data-*`; os clipes animados levam `class="clip"`; as timelines GSAP se registram em `window.__timelines`.

```html
<div data-composition-id="intro" data-start="0" data-width="1920" data-height="1080">
  <video class="clip" data-start="0" data-duration="6" data-track-index="0" src="bg.mp4" muted playsinline></video>
  <h1 class="clip" data-start="1" data-duration="4" data-track-index="1">Launch day</h1>
</div>
```

O renderizador busca cada quadro no Chrome headless e codifica com FFmpeg: preciso no quadro e reproduzível. É por isso que ele encaixa em pipelines de CI.

---

## 5. Blocos do catálogo

Transições, overlays e gráficos prontos:

```bash
npx hyperframes add flash-through-white   # transição shader
npx hyperframes add instagram-follow      # overlay social
npx hyperframes add data-chart            # gráfico animado
```

Catálogo completo: https://hyperframes.heygen.com/catalog

---

## 6. Links

- Repo: https://github.com/heygen-com/hyperframes
- Docs e quickstart: https://hyperframes.heygen.com
- Studio / playground: https://www.hyperframes.dev
- Licença: Apache 2.0 (upstream)

---

*Travou? O Discord oficial e o GitHub Issues são os canais de suporte.*

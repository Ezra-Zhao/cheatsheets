# 🎬 HyperFrames — guía rápida (Español)

> Comandos verificados con el README de [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) (2026-10-12).
> Qué es: escribes HTML y obtienes un vídeo renderizado. Un framework open-source que convierte HTML, CSS, medios y animaciones "seekables" en MP4 deterministas: misma entrada, misma salida, siempre.

**Requisitos:** Node.js 22+ y FFmpeg.

---

## 0. Instalación

Dos caminos: que lo conduzca un agente de código con IA (el pensado por el proyecto) o usar tú la CLI.

**Plugin para Claude Code:**

```bash
claude plugin marketplace add heygen-com/hyperframes
claude plugin install hyperframes@hyperframes
```

Después invoca `/hyperframes:hyperframes` en el agente. El plugin trae guías también para Copilot, VS Code, Cursor y Gemini CLI.

**Skills sueltas (cualquier agente, OpenCode incluido):**

```bash
npx skills add heygen-com/hyperframes                 # selector interactivo: elige el grupo Core Skills
npx skills add heygen-com/hyperframes --all            # las 21 skills publicadas, sin selector
npx skills add heygen-com/hyperframes --skill figma    # una sola skill (nombre sin barra)
npx hyperframes skills update                          # sin interacción: instala/actualiza justo el set core
```

Con el set core basta: el router `/hyperframes` instala cada flujo de creación bajo demanda.

---

## 1. Primer vídeo con la CLI

```bash
npx hyperframes init my-video
cd my-video
npx hyperframes preview      # vista previa en el navegador con recarga en vivo
npx hyperframes render       # renderiza a MP4
```

Sin paso de build: la composición es un `index.html` que se reproduce tal cual. La CLI también incluye `lint`, `check`, `snapshot`, `publish` y `doctor`.

---

## 2. Las 21 skills, por caso de uso

Contadas en la carpeta `skills/` del repo: 21. Toda petición empieza por el router:

| Skill | Cuándo usarla |
|---|---|
| `/hyperframes` | **Léela primero.** Cualquier "hazme un vídeo / una presentación / una animación". Confirma el encargo y deriva al flujo correcto de abajo. |

**Flujos de creación** (el router los instala bajo demanda):

| Skill | Caso de uso |
|---|---|
| `/product-launch-video` | Demos de producto y vídeos de lanzamiento desde la URL de un sitio, un brief o un guion; tours del sitio y clips sociales (punto dulce 30–90 s, hasta ~3 min) |
| `/faceless-explainer` | Explicar un tema desde texto plano; todo el visual se genera (tipografía, diagramas, data-viz) |
| `/pr-to-video` | Un pull request de GitHub convertido en vídeo de changelog o presentación de feature (lee el PR con la CLI `gh`) |
| `/talking-head-recut` | Pódcast a vídeo: un vídeo existente de entrevista o talking-head recibe rótulos, datos destacados, títulos cinéticos, citas y PiP |
| `/embedded-captions` | Subtítulos incrustados en un vídeo talking-head ya grabado; el metraje no se toca |
| `/motion-graphics` | Piezas cortas sin narración (menos de ~10 s): tipografía cinética, un dato o gráfico que entra con fuerza, logo sting, titular animado — aquí viven las animaciones rápidas de datos/gráficos y los clips verticales para redes. MP4 o overlay transparente |
| `/music-to-video` | Una pista de música se convierte en vídeo sincronizado al ritmo: lyric video, slideshow o promo cinética |
| `/slideshow` | Pitch decks y presentaciones como deck navegable (no es un vídeo renderizado) |
| `/general-video` | Todo lo demás: piezas multiescena, brand reels, tarjetas de título, loops |
| `/remotion-to-hyperframes` | Migrar una composición existente de Remotion (React) a HTML de HyperFrames |

**Skills de dominio** (capas atómicas que componen los flujos):

| Skill | Qué cubre |
|---|---|
| `/hyperframes-core` | El contrato de composición: atributos `data-*` de tiempo, `class="clip"`, pistas, subcomposiciones, reglas de determinismo |
| `/hyperframes-animation` | Reglas de movimiento, planos de escena, transiciones; adaptadores para GSAP, Lottie, Three.js, Anime.js, CSS, WAAPI |
| `/hyperframes-keyframes` | Keyframes seguros para seek en varios runtimes, más el diagnóstico `hyperframes keyframes` |
| `/hyperframes-creative` | Dirección creativa: `frame.md` / `design.md`, paletas, tipografía, narración, planificación de beats |
| `/hyperframes-cli` | El ciclo de la CLI, más render en la nube de HeyGen (`cloud render`) y AWS Lambda (`lambda deploy / render / progress`) |
| `/hyperframes-audio` | Mezclar el audio ya puesto en la composición: hueco para la voz, cadena EQ/compresor/limitador, automatización, buses de submezcla |
| `/hyperframes-registry` | Buscar y conectar bloques y componentes del catálogo con `hyperframes catalog` / `hyperframes add` |
| `/hyperframes-studio` | La superficie del editor Studio en el navegador |
| `/media-use` | Abastecimiento de medios: BGM, SFX, imágenes, voz, subtítulos, quitar fondos — todo resuelto a archivos locales |
| `/figma` | Importar assets, tokens y storyboards de Figma a una composición |

---

## 3. Tres flujos para arrancar

**1. Intro de producto, ruta agente.** Instala las skills y pide al router:

> Con `/hyperframes`, haz una intro de 10 segundos para mi producto: título que aparece con fade sobre un vídeo de fondo y música suave debajo.

**2. Notas de versión en vídeo.** Apunta el flujo de PR a un pull request:

> `/pr-to-video` — convierte `owner/repo#123` en un vídeo de changelog de 45 segundos, con narración y subtítulos.

**3. Clip de pódcast, sin agente.** Crea el proyecto a mano y viste una entrevista grabada:

```bash
npx hyperframes init podcast-clip
# mete tu archivo talking-head, añade overlays con /talking-head-recut,
# o incrusta subtítulos con /embedded-captions
npx hyperframes preview
npx hyperframes render
```

---

## 4. El contrato de composición en 10 líneas

Una composición es un árbol de elementos HTML. Los tiempos viven en atributos `data-*`; los clips animados llevan `class="clip"`; las líneas de GSAP se registran en `window.__timelines`.

```html
<div data-composition-id="intro" data-start="0" data-width="1920" data-height="1080">
  <video class="clip" data-start="0" data-duration="6" data-track-index="0" src="bg.mp4" muted playsinline></video>
  <h1 class="clip" data-start="1" data-duration="4" data-track-index="1">Launch day</h1>
</div>
```

El renderizador busca cada fotograma en Chrome headless y codifica con FFmpeg: preciso al fotograma y reproducible. Por eso encaja en pipelines de CI.

---

## 5. Bloques del catálogo

Transiciones, overlays y gráficos listos para usar:

```bash
npx hyperframes add flash-through-white   # transición shader
npx hyperframes add instagram-follow      # overlay social
npx hyperframes add data-chart            # gráfico animado
```

Catálogo completo: https://hyperframes.heygen.com/catalog

---

## 6. Enlaces

- Repo: https://github.com/heygen-com/hyperframes
- Docs y quickstart: https://hyperframes.heygen.com
- Studio / playground: https://www.hyperframes.dev
- Licencia: Apache 2.0 (upstream)

---

*¿Atascado? El Discord oficial y GitHub Issues son los canales de soporte.*

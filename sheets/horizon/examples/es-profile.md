# Plantilla de profile en español: tech-news-es

Traducción de estudio, pendiente de revisión por un hablante nativo.

Para qué sirve: el resumen que genera Horizon sale solo en inglés y chino. Si los prompts de un profile están escritos en español, la selección, la puntuación y la redacción salen en español. Esta plantilla adapta el profile oficial `tech-news` (carpeta `profiles/tech-news/` del repo de Thysrael/Horizon, revisada el 2026-11-05) y se puede copiar tal cual.

## Paso 1: crea la carpeta del profile

Crea `profiles/tech-news-es/` con estos cuatro archivos (los mismos nombres que usa el profile oficial):

- `profile.json`
- `match.md`
- `analysis.md`
- `enrichment.md`

## Paso 2: profile.json

Copia esto como `profiles/tech-news-es/profile.json`. Los campos `id`, `name`, `display_names`, `match`, `analysis` y `enrichment.blocks` (con `id`, `type`, `tools`, `primary`, `optional`) son los mismos que trae el `profile.json` oficial de `tech-news`; solo cambian el id, el nombre visible y el idioma de los bloques.

```json
{
  "id": "tech-news-es",
  "name": "Technology News (Espanol)",
  "display_names": {
    "es": "Noticias de tecnologia",
    "zh": "科技新闻"
  },
  "match": "match.md",
  "analysis": "analysis.md",
  "enrichment": {
    "prompt": "enrichment.md",
    "blocks": [
      { "id": "summary", "type": "section", "tools": [], "primary": true },
      { "id": "background", "type": "section", "tools": ["history_search", "web_search"] },
      { "id": "impact", "type": "section", "tools": ["web_search"], "optional": true },
      { "id": "community_discussion", "type": "section", "tools": [], "optional": true }
    ]
  }
}
```

## Paso 3: match.md (en español)

```markdown
# Que entra en este profile

Este profile cubre noticias de tecnologia de actualidad: lanzamientos importantes,
investigacion en software e inteligencia artificial, hardware, codigo abierto y
movimientos relevantes de la industria.

Deja fuera: tutoriales paso a paso (van a un profile de blog tecnico), contenido
promocional sin sustancia y notas de version menores sin impacto para el lector.
```

## Paso 4: analysis.md (en español)

```markdown
# Objetivo de evaluacion

Evaluar la importancia de las noticias de tecnologia para lectores interesados en
ingenieria de software, inteligencia artificial, aprendizaje automatico, sistemas,
hardware, codigo abierto y la industria tecnologica.

# Rubrica de puntuacion

- **9-10: Rompedor.** Avances mayores, cambios de paradigma, versiones principales
  de tecnologias muy usadas, resultados de investigacion significativos o anuncios
  que cambian la industria.
- **7-8: Valor alto.** Desarrollos importantes que merecen atencion pronta:
  analisis tecnicos profundos, enfoques nuevos, herramientas y bibliotecas valiosas.
- **5-6: Interesante.** Mejoras incrementales, tutoriales utiles o temas que vale
  la pena conocer sin urgencia.
- **3-4: Prioridad baja.** Actualizaciones rutinarias, conocimiento comun,
  tratamiento superficial o contenido dominado por promocion.
- **0-2: Ruido.** Spam, temas fuera de alcance, novedades triviales o publicidad pura.

# Guia de evaluacion

Ten en cuenta la profundidad tecnica, la novedad, el impacto probable, la calidad
de la fuente y la relevancia para la ingenieria de software y los sistemas de IA.
Un debate sustantivo en la comunidad suma valor, pero la popularidad no equivale a
importancia tecnica. No premies titulares exagerados. Escribe todo el analisis y
las etiquetas (de tres a cinco por pieza) en espanol.
```

## Paso 5: enrichment.md (en español)

```markdown
# Como escribir cada pieza seleccionada

Escribe todo el resumen en espanol, con este orden de bloques:

1. **Resumen**: que paso, en dos o tres frases directas, sin traducir el titular
   palabra por palabra.
2. **Contexto**: antecedentes necesarios para entender la noticia; usa busqueda
   en el historial y en la web cuando aporten datos verificables.
3. **Impacto** (opcional): por que importa y a quien le afecta.
4. **Discusion de la comunidad** (opcional): que se esta debatiendo, con las
   posturas enfrentadas si las hay.

Titula cada seccion del resumen diario en espanol (por ejemplo: "## Noticias de
tecnologia") y conserva los enlaces a las fuentes originales.
```

## Paso 6: registralo en data/config.json

El umbral y la deduplicacion NO van en los archivos del profile: van en
`processing.profile_settings`, con la misma forma que trae `data/config.example.json`
para `tech-news`. Agrega tu profile ahi y cuelga de el las fuentes que quieras:

```json
{
  "processing": {
    "profile_settings": {
      "tech-news-es": { "threshold": 7.0, "topic_dedup": true }
    }
  },
  "sources": {
    "rss": [
      { "name": "Simon Willison", "url": "https://simonwillison.net/atom/everything/", "category": "ai-tools", "profile": "tech-news-es" }
    ]
  }
}
```

Si generaste tu config con el asistente (`uv run horizon-wizard`), agrega este
bloque despues sobre el archivo generado: es el mismo campo, solo cambia el nombre
del profile. Sin este registro, el profile nuevo no se usa.

## Paso 7: corre una edicion y revisa

```bash
uv run horizon
```

El resumen sale en `data/summaries/`. Revisa que los titulos, el analisis y las
etiquetas esten en espanol; si alguna pieza sale en ingles, refuerza la instruccion
de idioma al final de `analysis.md` y de `enrichment.md`.

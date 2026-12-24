# Hoja de trucos de journalctl

[![GitHub](https://img.shields.io/badge/GitHub-Ezra--Zhao%2Fjournalctl--cheatsheet-blue?logo=github)](https://github.com/Ezra-Zhao/journalctl-cheatsheet) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/Ezra-Zhao/journalctl-cheatsheet/pulls)

¿Te resulta útil? Dale una ⭐ y siéntete libre de abrir issues y pull requests.

> 🌍 **Idiomas / Languages**: [中文](README.md) · [English](CHEATSHEET.md) · **Español** · [Português](README.pt.md)

Una página. Treinta entradas: leer el diario en el orden que de verdad necesitas; arranques y ventanas de tiempo; filtrar por unidad, prioridad, patrón y campos crudos; los formatos de salida que convierten journalctl en una herramienta de scripting y no en un paginador; y los comandos de mantenimiento — incluidos los dos que deliberadamente **no** ejecutamos. Nada de folclore: 36 aserciones **ejecutadas de verdad** contra el diario vivo de esta máquina (systemd 255), plantando mensajes sonda con `logger` y `systemd-cat` bajo una etiqueta única, con contenido, prioridad y origen conocidos de antemano. Donde la realidad corrigió lo que se suele creer (este diario guarda un solo arranque y ningún archivo archivado; `--verify` protesta contra el archivo activo), la hoja lo dice. `--vacuum-*`, `--rotate` y `--flush` borran datos o cambian estado: se comprobaron solo contra `--help` y la página man, sin ejecutar, y cada entrada lo indica.

Documentación oficial: https://www.freedesktop.org/software/systemd/man/latest/journalctl.html

## Para quién es

- Quien lleva media hora pasando páginas del diario sin encontrar el error de hace un minuto.
- Quien escribe scripts de monitorización: cómo obtener salida comparable por máquina, y si un resultado vacío significa «no hay logs» o «etiqueta mal escrita».
- Quien administra varias máquinas: si el arranque anterior sigue en el diario, cuánto disco ocupa, cómo montar el diario de un sistema muerto.
- Quien ya se quemó con «No entries»: una unidad o etiqueta mal escrita no da error, da vacío.

## Cómo usarla

- **Imprímela y pégala en la pared**: una página, diseñada para imprimirse.
- **Guárdala en el teléfono** para incidentes en producción.
- **Úsala como índice**: 6 entradas de lectura, 5 de arranques y tiempo, 7 de filtros, 6 de formatos de salida y 6 de mantenimiento y archivos.

## Pruébalo en 30 segundos

```bash
journalctl --version                    # confirma primero la versión (entorno verificado: systemd 255)
journalctl -b -p err --no-pager         # errores o peor desde este arranque
journalctl -u ssh.service -f            # sigue un servicio en vivo
```

## La combinación de oro

```bash
journalctl --no-pager -u <servicio> --since "1 hour ago" -p warning   # el trío del incidente: unidad × ventana × prioridad
```

## Qué cubre

| Sección | Entradas | Contenido |
|---|---|---|
| 📖 Lectura | 6 | todo y --no-pager, -n, -f, -r, -e, -k |
| 🕐 Arranques y tiempo | 5 | -b, --list-boots y -b -1, --since/--until, tiempos relativos, ventana × unidad |
| 🎯 Filtros | 7 | -u, varios -u, -p nivel, -p rango, -g regex, -t etiqueta, campos crudos |
| 🖨️ Salida | 6 | -o cat, -o json/json-pretty, -o verbose, short-iso/short-full, -o export, --output-fields y -x |
| 🧹 Mantenimiento | 6 | --disk-usage, --vacuum (no ejecutado), --verify, --file/--directory, --header, --sync |
| **Total** | **30** | |

## Por qué estas 30

1. **Un resultado vacío no significa «no hay logs».** Unidad o etiqueta mal escrita: journalctl no protesta, devuelve `-- No entries --` (verificado). Valida tu comando con una etiqueta que seguro existe antes de concluir nada.
2. **`-p err` es un techo, no un nivel.** Significa err y más grave (niveles 0–3). Con tres sondas (err/warning/info), solo sobrevivió la de err. Para una banda hay que escribir `-p warning..err`, y al revés es otro vacío silencioso.
3. **El arranque anterior puede no estar.** `--list-boots` aquí muestra un solo arranque y `-b -1` falla con código 1: almacenamiento volátil o rotación. Compruébalo antes de prometer los logs del arranque pasado.
4. **`--verify` es para archivos archivados.** Contra el archivo activo, en escritura, reportó `File corruption detected` (verificado): es un artefacto de la concurrencia, no un diario enfermo.

## Contribuir

¿Encontraste un error o un caso que falta? Abre un issue o un PR. Antes de enviar un comando, ejecútalo de verdad y anota tu `systemd --version`: esta hoja solo imprime lo que se ha ejecutado, y dice claramente lo que no.

## Más hojas de trucos (del mismo autor)

- [Hoja de trucos de tcpdump](https://github.com/Ezra-Zhao/tcpdump-cheatsheet) — 44 aserciones superadas
- [Hoja de trucos de TypeScript](https://github.com/Ezra-Zhao/typescript-cheatsheet) — 70 aserciones de compilación superadas
- [Hoja de trucos de tar](https://github.com/Ezra-Zhao/tar-cheatsheet) — 63 aserciones superadas
- [Hoja de trucos de lsof](https://github.com/Ezra-Zhao/lsof-cheatsheet) — 50 aserciones superadas
- [Hoja de trucos de grep](https://github.com/Ezra-Zhao/grep-cheatsheet) — 57 aserciones superadas
- [Hoja de trucos de awk](https://github.com/Ezra-Zhao/awk-cheatsheet) — 65 aserciones superadas
- [Hoja de trucos de find + xargs](https://github.com/Ezra-Zhao/find-xargs-cheatsheet) — 65 aserciones superadas
- [Hoja de trucos de systemd](https://github.com/Ezra-Zhao/systemd-cheatsheet) — 76 aserciones superadas
- [Hoja de trucos de kubectl](https://github.com/Ezra-Zhao/kubectl-cheatsheet) — 75 aserciones superadas
- [Hoja de trucos de tmux](https://github.com/Ezra-Zhao/tmux-cheatsheet) — 73 aserciones superadas
- [Hoja de trucos de expresiones regulares](https://github.com/Ezra-Zhao/regex-cheatsheet) — 100 aserciones superadas
- [Hoja de trucos de jq](https://github.com/Ezra-Zhao/jq-cheatsheet) — 48 aserciones superadas
- [Hoja de trucos de curl](https://github.com/Ezra-Zhao/curl-cheatsheet) — 46 aserciones superadas
- [Hoja de trucos de Docker](https://github.com/Ezra-Zhao/docker-cheatsheet) — 44 aserciones superadas
- [Hoja de trucos de ffmpeg](https://github.com/Ezra-Zhao/ffmpeg-cheatsheet) — 37 aserciones superadas
- [Hoja de trucos de Git](https://github.com/Ezra-Zhao/git-cheatsheet) — 30 aserciones superadas
- [Hoja de trucos de SQL](https://github.com/Ezra-Zhao/sql-cheatsheet) — 30 aserciones superadas
- [Hoja de trucos de SSH](https://github.com/Ezra-Zhao/ssh-cheatsheet) — 26 aserciones superadas
- [Hoja de trucos de Vim](https://github.com/Ezra-Zhao/vim-cheatsheet) — 22 aserciones superadas

## Licencia

MIT © 2026 Guangyi Zhao

---

📬 Discusión y aviso de nuevas hojas: Telegram [t.me/EzraZhao777](https://t.me/EzraZhao777) (lanzamientos, erratas y votaciones de temas)

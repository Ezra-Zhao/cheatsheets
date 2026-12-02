# Hoja de trucos de TypeScript

[![GitHub](https://img.shields.io/badge/GitHub-Ezra--Zhao%2Ftypescript--cheatsheet-blue?logo=github)](https://github.com/Ezra-Zhao/typescript-cheatsheet) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/Ezra-Zhao/typescript-cheatsheet/pulls)

¿Te resulta útil? Dale una ⭐ y siéntete libre de abrir issues y pull requests.

> 🌍 **Idiomas / Languages**: [中文](README.md) · [English](CHEATSHEET.md) · **Español** · [Português](README.pt.md)

Una página. Treinta entradas: las anotaciones que vale la pena escribir y las que debe escribir la inferencia; cómo estrechar un tipo unión hasta el miembro que tienes en la mano; la maquinaria de genéricos y álgebra de tipos (`keyof`, tipos mapeados, condicionales con `infer`, tipos de plantilla literal); los tipos utilitarios; y las fronteras de confianza (`unknown`, tipos con marca, guardas de payload) que deciden si el código generado se verifica o simplemente se cree. Contexto: según GitHub Octoverse 2025 (publicado el 2025-10-28), TypeScript se convirtió en agosto de 2025 en el lenguaje más usado de GitHub por número de contribuidores — y que el sistema de tipos haga más fiable la programación asistida por IA es una de las razones. Nada de folclore: cada fragmento se **compiló de verdad** con `tsc --strict` (TypeScript 5.9.3), cada tipo afirmado se demostró con una aserción de identidad de tipos, y cada error citado en un comentario se reprodujo antes, con su código real.

Documentación oficial: https://www.typescriptlang.org/docs/handbook/intro.html

## Para quién es

- Quien escribe TS a diario pero adivina los genéricos: `keyof`, acceso indexado, tipos mapeados y condicionales aparecen con ejemplos mínimos que compilan.
- Quien deja que la IA escriba código y teme el «funciona pero el tipo miente»: la frontera `unknown`, las guardas de payload, los tipos con marca y el coste real de `as` están en la sección de confianza.
- Quien se ahoga en errores de tsc: la última entrada desmonta un TS2345 y enseña a leerlo de derecha a izquierda.
- Quien migra desde JavaScript: qué anotar, qué inferir, y cómo se reparten el trabajo `interface` y `type`.

## Cómo usarla

- **Imprímela y pégala en la pared**: una página, diseñada para imprimirse.
- **Guárdala en el teléfono** para consultarla mientras programas.
- **Úsala como índice**: las treinta entradas cubren el conjunto diario de TypeScript — 7 de fundamentos, 4 de estrechamiento y exhaustividad, 6 de genéricos y álgebra de tipos, 3 de operadores y tipos utilitarios, 4 de fronteras de confianza, 6 de clases, módulos y compilador.

## Pruébalo en 30 segundos

```bash
npx tsc --version              # confirma primero la versión (entorno verificado: 5.9.3)
npx tsc --strict --noEmit demo.ts   # así se verificó esta hoja: compila en estricto o no se imprime
```

## La combinación de oro

```ts
const raw: unknown = JSON.parse(text);   // en la frontera, primero unknown
if (isPayload(raw)) { /* validado campo a campo, recién entonces es Payload */ }
```

## Qué contiene

| Sección | Entradas | Contenido |
|---|---|---|
| 🧱 Fundamentos | 7 | Anotaciones e inferencia, arrays/tuplas/readonly, objetos opcionales y de solo lectura, interface vs type, uniones e intersecciones, literales y as const, enum vs objetos constantes |
| 🧭 Estrechamiento y exhaustividad | 4 | Estrechar con typeof/in/instanceof, uniones discriminadas, predicados y funciones de aserción, exhaustividad con never |
| 🏗️ Genéricos y álgebra de tipos | 6 | Genéricos con restricciones, keyof y typeof, acceso indexado, tipos mapeados, condicionales e infer, tipos de plantilla literal |
| 🛠️ Operadores y tipos utilitarios | 3 | satisfies, utilitarios I (Partial/Pick/Omit…), utilitarios II (ReturnType/Parameters/Awaited) |
| 🔐 Fronteras de confianza | 4 | unknown/any/never, tipos con marca, guarda de payloads JSON, el coste real de as y ! |
| 📦 Clases, módulos y compilador | 6 | Clases y propiedades de parámetro, import type, archivos de declaración, los dos interruptores strict clave, async y Promise, leer un error de tsc |
| **Total** | **30** | |

## Por qué estas 30 entradas

1. **Los tipos son un contrato para el verificador, no comentarios para humanos.** Cada tipo afirmado en esta hoja (que `get("port")` es `number` y no una unión, por ejemplo) se demostró con una aserción de identidad de tipos.
2. **Un error se reproduce antes de citarse.** Cada código tras un ✗ (TS18046, TS2322, TS2345, TS2352…) salió de la salida real de tsc sobre un archivo mínimo. Y los dos casos de control importan igual: un enum numérico rechaza el literal que no es miembro (`Color = 99` da TS2322) pero acepta cualquier valor de tipo `number`; y el código rechazado en estricto compila sin los flags — la hoja lo dice.
3. **La línea de la era de la IA está en la frontera de los datos.** Los tipos se borran al ejecutar y `JSON.parse` devuelve `any`; la disciplina aquí es nombrar `unknown` en la frontera, validar campo a campo y fundir el tipo con marca solo tras validar.
4. **La exhaustividad convierte la unión en su propia lista de tareas.** Añade un miembro a la unión y cada switch que no lo trate fallará en la línea del `never` — el mecanismo antidescuidos más barato de TS.

## Se aceptan PR

¿Encontraste un error o un caso que vale la pena añadir? Abre un issue o un PR. Antes de enviar un fragmento, compílalo de verdad con `tsc --strict` e indica tu `tsc --version` — esta hoja solo imprime lo que el compilador ha aceptado (los errores citados, en cambio, deben traer su reproducción mínima).

## Más hojas del mismo autor

- [Hoja de tar](https://github.com/Ezra-Zhao/tar-cheatsheet) — 63 aserciones superadas
- [Hoja de lsof](https://github.com/Ezra-Zhao/lsof-cheatsheet) — 50 aserciones superadas
- [Hoja de grep](https://github.com/Ezra-Zhao/grep-cheatsheet) — 57 aserciones superadas
- [Hoja de awk](https://github.com/Ezra-Zhao/awk-cheatsheet) — 65 aserciones superadas
- [Hoja de find + xargs](https://github.com/Ezra-Zhao/find-xargs-cheatsheet) — 65 aserciones superadas
- [Hoja de systemd](https://github.com/Ezra-Zhao/systemd-cheatsheet) — 76 aserciones superadas
- [Hoja de kubectl](https://github.com/Ezra-Zhao/kubectl-cheatsheet) — 75 aserciones superadas
- [Hoja de tmux](https://github.com/Ezra-Zhao/tmux-cheatsheet) — 73 aserciones superadas
- [Hoja de expresiones regulares](https://github.com/Ezra-Zhao/regex-cheatsheet) — 100 aserciones superadas
- [Hoja de jq](https://github.com/Ezra-Zhao/jq-cheatsheet) — 48 aserciones superadas
- [Hoja de curl](https://github.com/Ezra-Zhao/curl-cheatsheet) — 46 aserciones superadas
- [Hoja de Docker](https://github.com/Ezra-Zhao/docker-cheatsheet) — 44 aserciones superadas
- [Hoja de ffmpeg](https://github.com/Ezra-Zhao/ffmpeg-cheatsheet) — 37 aserciones superadas
- [Hoja de Git](https://github.com/Ezra-Zhao/git-cheatsheet) — 30 aserciones superadas
- [Hoja de SQL](https://github.com/Ezra-Zhao/sql-cheatsheet) — 30 aserciones superadas
- [Hoja de SSH](https://github.com/Ezra-Zhao/ssh-cheatsheet) — 26 aserciones superadas
- [Hoja de Vim](https://github.com/Ezra-Zhao/vim-cheatsheet) — 22 aserciones superadas

## License

MIT © 2026 Guangyi Zhao

---

📬 Discusión y próximas hojas: Telegram [t.me/EzraZhao777](https://t.me/EzraZhao777) (lanzamientos, correcciones y votaciones de temas)

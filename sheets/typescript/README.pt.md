# Folha de dicas de TypeScript

[![GitHub](https://img.shields.io/badge/GitHub-Ezra--Zhao%2Ftypescript--cheatsheet-blue?logo=github)](https://github.com/Ezra-Zhao/typescript-cheatsheet) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/Ezra-Zhao/typescript-cheatsheet/pulls)

Achou útil? Dê uma ⭐ e fique à vontade para abrir issues e pull requests.

> 🌍 **Idiomas / Languages**: [中文](README.md) · [English](CHEATSHEET.md) · [Español](README.es.md) · **Português**

Uma página. Trinta entradas: as anotações que vale a pena escrever e as que a inferência deve escrever por você; como estreitar um tipo união até o membro que você tem em mãos; a maquinaria de genéricos e álgebra de tipos (`keyof`, tipos mapeados, condicionais com `infer`, tipos de template literal); os tipos utilitários; e as fronteiras de confiança (`unknown`, tipos com marca, guardas de payload) que decidem se o código gerado é verificado ou apenas acreditado. Contexto: segundo o GitHub Octoverse 2025 (publicado em 2025-10-28), o TypeScript se tornou, em agosto de 2025, a linguagem mais usada do GitHub em número de contribuidores — e o sistema de tipos tornar a programação assistida por IA mais confiável é uma das razões. Nada de folclore: cada trecho foi **compilado de verdade** com `tsc --strict` (TypeScript 5.9.3), cada tipo afirmado foi provado com uma asserção de identidade de tipos, e cada erro citado em comentário foi reproduzido antes, com seu código real.

Documentação oficial: https://www.typescriptlang.org/docs/handbook/intro.html

## Para quem é

- Quem escreve TS todo dia mas chuta os genéricos: `keyof`, acesso indexado, tipos mapeados e condicionais aparecem com exemplos mínimos que compilam.
- Quem deixa a IA escrever código e teme o «roda mas o tipo mente»: a fronteira `unknown`, as guardas de payload, os tipos com marca e o custo real do `as` estão na seção de confiança.
- Quem se afoga em erros do tsc: a última entrada desmonta um TS2345 e ensina a lê-lo da direita para a esquerda.
- Quem migra do JavaScript: o que anotar, o que inferir, e como `interface` e `type` dividem o trabalho.

## Como usar

- **Imprima e cole na parede**: uma página, feita para imprimir.
- **Guarde no telefone** para consultar enquanto programa.
- **Use como índice**: as trinta entradas cobrem o conjunto diário de TypeScript — 7 de fundamentos, 4 de estreitamento e exaustividade, 6 de genéricos e álgebra de tipos, 3 de operadores e tipos utilitários, 4 de fronteiras de confiança, 6 de classes, módulos e compilador.

## Teste em 30 segundos

```bash
npx tsc --version              # confirme primeiro a versão (ambiente verificado: 5.9.3)
npx tsc --strict --noEmit demo.ts   # foi assim que esta folha foi verificada: compila no estrito ou não imprime
```

## A combinação de ouro

```ts
const raw: unknown = JSON.parse(text);   // na fronteira, primeiro unknown
if (isPayload(raw)) { /* validado campo a campo, só então é Payload */ }
```

## O que contém

| Seção | Entradas | Conteúdo |
|---|---|---|
| 🧱 Fundamentos | 7 | Anotações e inferência, arrays/tuplas/readonly, objetos opcionais e somente leitura, interface vs type, uniões e interseções, literais e as const, enum vs objetos constantes |
| 🧭 Estreitamento e exaustividade | 4 | Estreitar com typeof/in/instanceof, uniões discriminadas, predicados e funções de asserção, exaustividade com never |
| 🏗️ Genéricos e álgebra de tipos | 6 | Genéricos com restrições, keyof e typeof, acesso indexado, tipos mapeados, condicionais e infer, tipos de template literal |
| 🛠️ Operadores e tipos utilitários | 3 | satisfies, utilitários I (Partial/Pick/Omit…), utilitários II (ReturnType/Parameters/Awaited) |
| 🔐 Fronteiras de confiança | 4 | unknown/any/never, tipos com marca, guarda de payloads JSON, o custo real de as e ! |
| 📦 Classes, módulos e compilador | 6 | Classes e propriedades de parâmetro, import type, arquivos de declaração, as duas chaves strict essenciais, async e Promise, ler um erro do tsc |
| **Total** | **30** | |

## Por que estas 30 entradas

1. **Tipos são um contrato para o verificador, não comentários para humanos.** Cada tipo afirmado nesta folha (que `get("port")` é `number` e não uma união, por exemplo) foi provado com uma asserção de identidade de tipos.
2. **Um erro se reproduz antes de ser citado.** Cada código após um ✗ (TS18046, TS2322, TS2345, TS2352…) saiu da saída real do tsc sobre um arquivo mínimo. E os dois casos de controle importam igual: um enum numérico rejeita o literal que não é membro (`Color = 99` dá TS2322) mas aceita qualquer valor de tipo `number`; e o código rejeitado no estrito compila sem as flags — a folha diz isso.
3. **A linha da era da IA está na fronteira dos dados.** Os tipos são apagados em tempo de execução e `JSON.parse` devolve `any`; a disciplina aqui é nomear `unknown` na fronteira, validar campo a campo e fundir o tipo com marca só depois de validar.
4. **A exaustividade transforma a união na sua própria lista de tarefas.** Adicione um membro à união e cada switch que não o tratar vai falhar na linha do `never` — o mecanismo anti-esquecimento mais barato do TS.

## PRs são bem-vindos

Encontrou um erro ou um caso que vale a pena adicionar? Abra uma issue ou um PR. Antes de enviar um trecho, compile-o de verdade com `tsc --strict` e indique seu `tsc --version` — esta folha só imprime o que o compilador aceitou (os erros citados, por sua vez, devem trazer a reprodução mínima).

## Mais folhas do mesmo autor

- [Folha de tar](https://github.com/Ezra-Zhao/tar-cheatsheet) — 63 asserções aprovadas
- [Folha de lsof](https://github.com/Ezra-Zhao/lsof-cheatsheet) — 50 asserções aprovadas
- [Folha de grep](https://github.com/Ezra-Zhao/grep-cheatsheet) — 57 asserções aprovadas
- [Folha de awk](https://github.com/Ezra-Zhao/awk-cheatsheet) — 65 asserções aprovadas
- [Folha de find + xargs](https://github.com/Ezra-Zhao/find-xargs-cheatsheet) — 65 asserções aprovadas
- [Folha de systemd](https://github.com/Ezra-Zhao/systemd-cheatsheet) — 76 asserções aprovadas
- [Folha de kubectl](https://github.com/Ezra-Zhao/kubectl-cheatsheet) — 75 asserções aprovadas
- [Folha de tmux](https://github.com/Ezra-Zhao/tmux-cheatsheet) — 73 asserções aprovadas
- [Folha de expressões regulares](https://github.com/Ezra-Zhao/regex-cheatsheet) — 100 asserções aprovadas
- [Folha de jq](https://github.com/Ezra-Zhao/jq-cheatsheet) — 48 asserções aprovadas
- [Folha de curl](https://github.com/Ezra-Zhao/curl-cheatsheet) — 46 asserções aprovadas
- [Folha de Docker](https://github.com/Ezra-Zhao/docker-cheatsheet) — 44 asserções aprovadas
- [Folha de ffmpeg](https://github.com/Ezra-Zhao/ffmpeg-cheatsheet) — 37 asserções aprovadas
- [Folha de Git](https://github.com/Ezra-Zhao/git-cheatsheet) — 30 asserções aprovadas
- [Folha de SQL](https://github.com/Ezra-Zhao/sql-cheatsheet) — 30 asserções aprovadas
- [Folha de SSH](https://github.com/Ezra-Zhao/ssh-cheatsheet) — 26 asserções aprovadas
- [Folha de Vim](https://github.com/Ezra-Zhao/vim-cheatsheet) — 22 asserções aprovadas

## License

MIT © 2026 Guangyi Zhao

---

📬 Discussão e próximas folhas: Telegram [t.me/EzraZhao777](https://t.me/EzraZhao777) (lançamentos, correções e votações de temas)

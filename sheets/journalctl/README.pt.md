# Folha de dicas do journalctl

[![GitHub](https://img.shields.io/badge/GitHub-Ezra--Zhao%2Fjournalctl--cheatsheet-blue?logo=github)](https://github.com/Ezra-Zhao/journalctl-cheatsheet) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/Ezra-Zhao/journalctl-cheatsheet/pulls)

Achou útil? Dê uma ⭐ e fique à vontade para abrir issues e pull requests.

> 🌍 **Idiomas / Languages**: [中文](README.md) · [English](CHEATSHEET.md) · [Español](README.es.md) · **Português**

Uma página. Trinta verbetes: ler o journal na ordem de que você realmente precisa; boots e janelas de tempo; filtrar por unidade, prioridade, padrão e campos crus; os formatos de saída que fazem do journalctl uma ferramenta de script e não um paginador; e os comandos de manutenção — incluindo os dois que deliberadamente **não** executamos. Nada de folclore: 36 asserções **executadas de verdade** contra o journal vivo desta máquina (systemd 255), plantando mensagens-sonda com `logger` e `systemd-cat` sob uma tag única, com conteúdo, prioridade e origem conhecidos de antemão. Onde a realidade corrigiu a crença comum (este journal guarda um único boot e nenhum arquivo arquivado; `--verify` protesta contra o arquivo ativo), a folha diz isso. `--vacuum-*`, `--rotate` e `--flush` apagam dados ou mudam estado: foram conferidos apenas contra o `--help` e a página man, sem executar, e cada verbete indica isso.

Documentação oficial: https://www.freedesktop.org/software/systemd/man/latest/journalctl.html

## Para quem é

- Quem passa meia hora paginando o journal sem achar o erro de um minuto atrás.
- Quem escreve scripts de monitoramento: como obter saída comparável por máquina, e se um resultado vazio significa «sem logs» ou «tag escrita errada».
- Quem administra várias máquinas: se o boot anterior ainda está no journal, quanto disco ele ocupa, como montar o journal de um sistema morto.
- Quem já se queimou com «No entries»: unidade ou tag mal escrita não dá erro, dá vazio.

## Como usar

- **Imprima e cole na parede**: uma página, feita para imprimir.
- **Guarde no telefone** para incidentes em produção.
- **Use como índice**: 6 verbetes de leitura, 5 de boots e tempo, 7 de filtros, 6 de formatos de saída e 6 de manutenção e arquivos.

## Experimente em 30 segundos

```bash
journalctl --version                    # confirme primeiro a versão (ambiente verificado: systemd 255)
journalctl -b -p err --no-pager         # erros ou pior desde este boot
journalctl -u ssh.service -f            # acompanhe um serviço ao vivo
```

## A combinação de ouro

```bash
journalctl --no-pager -u <serviço> --since "1 hour ago" -p warning   # o trio do incidente: unidade × janela × prioridade
```

## O que cobre

| Seção | Verbetes | Conteúdo |
|---|---|---|
| 📖 Leitura | 6 | tudo e --no-pager, -n, -f, -r, -e, -k |
| 🕐 Boots e tempo | 5 | -b, --list-boots e -b -1, --since/--until, tempos relativos, janela × unidade |
| 🎯 Filtros | 7 | -u, vários -u, -p nível, -p faixa, -g regex, -t tag, campos crus |
| 🖨️ Saída | 6 | -o cat, -o json/json-pretty, -o verbose, short-iso/short-full, -o export, --output-fields e -x |
| 🧹 Manutenção | 6 | --disk-usage, --vacuum (não executado), --verify, --file/--directory, --header, --sync |
| **Total** | **30** | |

## Por que estes 30

1. **Um resultado vazio não significa «sem logs».** Unidade ou tag mal escrita: o journalctl não reclama, devolve `-- No entries --` (verificado). Valide seu comando com uma tag que certamente existe antes de concluir qualquer coisa.
2. **`-p err` é um teto, não um nível.** Significa err e mais grave (níveis 0–3). Com três sondas (err/warning/info), só a de err sobreviveu. Para uma faixa, escreva `-p warning..err` — e o sentido inverso é outro vazio silencioso.
3. **O boot anterior pode não estar.** `--list-boots` aqui mostra um único boot e `-b -1` falha com código 1: armazenamento volátil ou rotação. Confira antes de prometer os logs do boot passado.
4. **`--verify` é para arquivos arquivados.** Contra o arquivo ativo, em escrita, ele reportou `File corruption detected` (verificado): é um artefato da concorrência, não um journal doente.

## Contribuir

Encontrou um erro ou um caso que falta? Abra uma issue ou um PR. Antes de enviar um comando, execute-o de verdade e anote seu `systemd --version`: esta folha só imprime o que foi executado — e diz claramente o que não foi.

## Mais folhas de dicas (do mesmo autor)

- [Folha de dicas do tcpdump](https://github.com/Ezra-Zhao/tcpdump-cheatsheet) — 44 asserções aprovadas
- [Folha de dicas do TypeScript](https://github.com/Ezra-Zhao/typescript-cheatsheet) — 70 asserções de compilação aprovadas
- [Folha de dicas do tar](https://github.com/Ezra-Zhao/tar-cheatsheet) — 63 asserções aprovadas
- [Folha de dicas do lsof](https://github.com/Ezra-Zhao/lsof-cheatsheet) — 50 asserções aprovadas
- [Folha de dicas do grep](https://github.com/Ezra-Zhao/grep-cheatsheet) — 57 asserções aprovadas
- [Folha de dicas do awk](https://github.com/Ezra-Zhao/awk-cheatsheet) — 65 asserções aprovadas
- [Folha de dicas do find + xargs](https://github.com/Ezra-Zhao/find-xargs-cheatsheet) — 65 asserções aprovadas
- [Folha de dicas do systemd](https://github.com/Ezra-Zhao/systemd-cheatsheet) — 76 asserções aprovadas
- [Folha de dicas do kubectl](https://github.com/Ezra-Zhao/kubectl-cheatsheet) — 75 asserções aprovadas
- [Folha de dicas do tmux](https://github.com/Ezra-Zhao/tmux-cheatsheet) — 73 asserções aprovadas
- [Folha de dicas de expressões regulares](https://github.com/Ezra-Zhao/regex-cheatsheet) — 100 asserções aprovadas
- [Folha de dicas do jq](https://github.com/Ezra-Zhao/jq-cheatsheet) — 48 asserções aprovadas
- [Folha de dicas do curl](https://github.com/Ezra-Zhao/curl-cheatsheet) — 46 asserções aprovadas
- [Folha de dicas do Docker](https://github.com/Ezra-Zhao/docker-cheatsheet) — 44 asserções aprovadas
- [Folha de dicas do ffmpeg](https://github.com/Ezra-Zhao/ffmpeg-cheatsheet) — 37 asserções aprovadas
- [Folha de dicas do Git](https://github.com/Ezra-Zhao/git-cheatsheet) — 30 asserções aprovadas
- [Folha de dicas do SQL](https://github.com/Ezra-Zhao/sql-cheatsheet) — 30 asserções aprovadas
- [Folha de dicas do SSH](https://github.com/Ezra-Zhao/ssh-cheatsheet) — 26 asserções aprovadas
- [Folha de dicas do Vim](https://github.com/Ezra-Zhao/vim-cheatsheet) — 22 asserções aprovadas

## Licença

MIT © 2026 Guangyi Zhao

---

📬 Discussão e aviso de novas folhas: Telegram [t.me/EzraZhao777](https://t.me/EzraZhao777) (lançamentos, erratas e votações de temas)

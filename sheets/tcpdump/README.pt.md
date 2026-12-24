# Folha de dicas do tcpdump

[![GitHub](https://img.shields.io/badge/GitHub-Ezra--Zhao%2Ftcpdump--cheatsheet-blue?logo=github)](https://github.com/Ezra-Zhao/tcpdump-cheatsheet) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/Ezra-Zhao/tcpdump-cheatsheet/pulls)

Achou útil? Dê uma ⭐ e fique à vontade para abrir issues e pull requests.

> 🌍 **Idiomas / Languages**: [中文](README.md) · [English](CHEATSHEET.md) · [Español](README.es.md) · **Português**

Uma página. Trinta verbetes: escolher a interface; os dois flags que impedem a resolução de nomes de mentir para você; filtros por host, porta e rede; filtros por protocolo (incluindo a armadilha da VLAN); combinar filtros com lógica de verdade; gravar, ler e rotacionar arquivos de captura; e ler a saída na profundidade de que você precisa. Nada de folclore: cada filtro e cada flag de saída foi **executado de verdade** — tcpdump 4.99.4 lendo um arquivo de teste determinístico de 12 pacotes (ICMP, TCP com carga HTTP, DNS sobre UDP, ARP, NTP e um pacote com tag VLAN 802.1Q), 44 asserções no total. Com honestidade: o kernel do nosso ambiente de verificação recusou a captura ao vivo (`Operation not permitted`, sem CAP_NET_RAW), então os três verbetes de captura ao vivo foram conferidos contra o `-h` e a página man, e a folha diz isso. Onde esta compilação surpreendeu (`tcp` puro não enxerga dentro de uma tag VLAN; `host` e `net` também capturam ARP; `-C` só aceita milhões inteiros de bytes), a folha conta como é.

Documentação oficial: https://www.tcpdump.org/manpages/tcpdump.1.html

## Para quem é

- Quem captura em produção e se afoga entre nomes resolvidos e tráfego irrelevante.
- Quem escreve scripts de captura: por que as contagens de um filtro não batem, por que a rotação não corta onde você esperava, como parar após N pacotes.
- Quem trabalha com VLAN: o pacote está no arquivo, mas `tcp` não encontra nenhum.
- Quem precisa de evidência: `-w` guarda os pacotes crus e `-r` permite reinterrogar o mesmo arquivo com outro filtro.

## Como usar

- **Imprima e cole na parede**: uma página, feita para imprimir.
- **Guarde no telefone** para quando precisar capturar em produção.
- **Use como índice**: 5 verbetes de início, 6 de filtros por host e porta, 5 de protocolos, 4 de lógica, 5 de arquivos de captura e 5 de leitura de saída.

## Experimente em 30 segundos

```bash
tcpdump --version              # confirme primeiro a versão (ambiente verificado: tcpdump 4.99.4)
sudo tcpdump -D                # lista as interfaces capturáveis
sudo tcpdump -i eth0 -nn -c 20 'tcp port 443'   # só 20 pacotes, tudo numérico
```

## A combinação de ouro

```bash
sudo tcpdump -i eth0 -nn -w incident.pcap 'host 203.0.113.80'  # guarde primeiro a evidência
tcpdump -nn -r incident.pcap 'tcp'    # interrogue depois, trocando o filtro quantas vezes quiser
```

## O que cobre

| Seção | Verbetes | Conteúdo |
|---|---|---|
| 🚀 Início | 5 | -D, -i em uma interface, -i any, -n, -nn |
| 🎯 Filtros por host e porta | 6 | host, src/dst host, net, port, src/dst port, portrange |
| 🔬 Protocolos | 5 | tcp, udp, icmp, arp, vlan e seu efeito de deslocamento |
| 🧩 Lógica | 4 | and, or, not, parênteses e ether host |
| 💾 Arquivos | 5 | -w, -r, -c, rotação -C/-W, rotação -G |
| 🔍 Saída | 5 | -v/-vv/-vvv, -X, -A, -e e -tttt, -s e -l |
| **Total** | **30** | |

## Por que estes 30

1. **`tcp` puro não enxerga dentro de uma tag VLAN.** O arquivo de teste tem 6 pacotes TCP e `tcp` encontra 5: o pacote com tag exige `vlan and tcp`, com `vlan` na frente, porque ele desloca onde cada primitiva seguinte olha.
2. **`host` e `net` também capturam ARP.** `host 192.168.1.1` retorna 3 pacotes, não 2: o who-has do ARP conta. Sem saber disso, suas contagens sempre erram por um.
3. **Sem `-nn`, esqueça o grep.** A porta 80 é impressa como `.http` e a 53 como `.domain`; seus padrões numéricos nunca casam. E resolver nomes gera o próprio tráfego DNS dentro da captura.
4. **A unidade do `-C` é um milhão de bytes, e esta compilação só aceita inteiros.** `-C 0.001` falha com `invalid file size` (verificado); os arquivos rotacionados se chamam `cap.pcap0`, sem ponto.

## Contribuir

Encontrou um erro ou um caso que falta? Abra uma issue ou um PR. Antes de enviar um comando, execute-o de verdade e anote seu `tcpdump --version`: esta folha só imprime o que foi executado — e diz claramente o que não foi.

## Mais folhas de dicas (do mesmo autor)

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

# Hoja de trucos de tcpdump

[![GitHub](https://img.shields.io/badge/GitHub-Ezra--Zhao%2Ftcpdump--cheatsheet-blue?logo=github)](https://github.com/Ezra-Zhao/tcpdump-cheatsheet) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/Ezra-Zhao/tcpdump-cheatsheet/pulls)

¿Te resulta útil? Dale una ⭐ y siéntete libre de abrir issues y pull requests.

> 🌍 **Idiomas / Languages**: [中文](README.md) · [English](CHEATSHEET.md) · **Español** · [Português](README.pt.md)

Una página. Treinta entradas: elegir interfaz; los dos flags que impiden que la resolución de nombres te mienta; filtros por host, puerto y red; filtros por protocolo (incluida la trampa VLAN); combinar filtros con lógica de verdad; escribir, leer y rotar archivos de captura; y leer la salida con la profundidad que necesitas. Nada de folclore: cada filtro y cada flag de salida se **ejecutó de verdad** — tcpdump 4.99.4 leyendo un archivo de prueba determinista de 12 paquetes (ICMP, TCP con carga HTTP, DNS sobre UDP, ARP, NTP y un paquete con etiqueta VLAN 802.1Q), 44 aserciones en total. Con honestidad: el núcleo de nuestro entorno de verificación rechazó la captura en vivo (`Operation not permitted`, sin CAP_NET_RAW), así que las tres entradas de captura en vivo se comprobaron contra `-h` y la página man, y la hoja lo dice. Donde esta compilación sorprendió (`tcp` a secas no ve dentro de una etiqueta VLAN; `host` y `net` también capturan ARP; `-C` solo acepta millones enteros de bytes), la hoja lo cuenta tal cual.

Documentación oficial: https://www.tcpdump.org/manpages/tcpdump.1.html

## Para quién es

- Quien captura en producción y se ahoga entre nombres resueltos y tráfico irrelevante.
- Quien escribe scripts de captura: por qué los conteos de un filtro no cuadran, por qué la rotación no corta donde esperabas, cómo parar tras N paquetes.
- Quien trabaja con VLAN: el paquete está en el archivo, pero `tcp` no encuentra ni uno.
- Quien necesita evidencia: `-w` guarda los paquetes crudos y `-r` permite reinterrogar el mismo archivo con otro filtro.

## Cómo usarla

- **Imprímela y pégala en la pared**: una página, diseñada para imprimirse.
- **Guárdala en el teléfono** para cuando toque capturar en producción.
- **Úsala como índice**: 5 entradas de inicio, 6 de filtros por host y puerto, 5 de protocolos, 4 de lógica, 5 de archivos de captura y 5 de lectura de salida.

## Pruébalo en 30 segundos

```bash
tcpdump --version              # confirma primero la versión (entorno verificado: tcpdump 4.99.4)
sudo tcpdump -D                # lista las interfaces capturables
sudo tcpdump -i eth0 -nn -c 20 'tcp port 443'   # solo 20 paquetes, todo numérico
```

## La combinación de oro

```bash
sudo tcpdump -i eth0 -nn -w incident.pcap 'host 203.0.113.80'  # guarda primero la evidencia
tcpdump -nn -r incident.pcap 'tcp'    # interrógala después, cambiando el filtro las veces que quieras
```

## Qué cubre

| Sección | Entradas | Contenido |
|---|---|---|
| 🚀 Inicio | 5 | -D, -i en una interfaz, -i any, -n, -nn |
| 🎯 Filtros por host y puerto | 6 | host, src/dst host, net, port, src/dst port, portrange |
| 🔬 Protocolos | 5 | tcp, udp, icmp, arp, vlan y su efecto de desplazamiento |
| 🧩 Lógica | 4 | and, or, not, paréntesis y ether host |
| 💾 Archivos | 5 | -w, -r, -c, rotación -C/-W, rotación -G |
| 🔍 Salida | 5 | -v/-vv/-vvv, -X, -A, -e y -tttt, -s y -l |
| **Total** | **30** | |

## Por qué estas 30

1. **`tcp` a secas no ve dentro de una etiqueta VLAN.** El archivo de prueba tiene 6 paquetes TCP y `tcp` encuentra 5: el etiquetado exige `vlan and tcp`, con `vlan` delante, porque desplaza dónde mira cada primitiva siguiente.
2. **`host` y `net` también capturan ARP.** `host 192.168.1.1` da 3 paquetes, no 2: el who-has de ARP cuenta. Sin saberlo, tus conteos siempre fallan por uno.
3. **Sin `-nn`, olvídate de hacer grep.** El puerto 80 se imprime `.http` y el 53 `.domain`; tus patrones numéricos no coinciden nunca. Y resolver nombres genera su propio tráfico DNS dentro de la captura.
4. **La unidad de `-C` es el millón de bytes, y esta compilación solo acepta enteros.** `-C 0.001` falla con `invalid file size` (verificado); los archivos rotados se llaman `cap.pcap0`, sin punto.

## Contribuir

¿Encontraste un error o un caso que falta? Abre un issue o un PR. Antes de enviar un comando, ejecútalo de verdad y anota tu `tcpdump --version`: esta hoja solo imprime lo que se ha ejecutado, y dice claramente lo que no.

## Más hojas de trucos (del mismo autor)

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

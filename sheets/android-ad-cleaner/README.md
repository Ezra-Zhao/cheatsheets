# 📱 Guía rápida: Android Ad Cleaner — quita la publicidad del sistema en tu móvil (ES · PT)

Una sola página para apagar los anuncios del sistema, las tendencias, los feeds de noticias y las notificaciones de marketing en móviles Android de marcas chinas (Xiaomi, OPPO, OnePlus, vivo, Honor), **sin root, sin desbloquear, sin flashear** — y reversible.

**Autor:** Ezra-Zhao · Octubre 2026

Proyecto original: https://github.com/rddmwmddr/android-ad-cleaner (más de 3.000 estrellas en sus primeros 3 días, octubre de 2026, licencia MIT)

> **Nota de autoría:** esta guía es una síntesis original, escrita por el autor a partir de su propio uso de la herramienta. No reproduce textos del proyecto original; si quieres el material completo, ve al repositorio enlazado. Xiaomi, OPPO, OnePlus, vivo y Honor venden estos mismos sistemas en América Latina y Brasil: la publicidad que trae tu teléfono es la misma que describe esta guía.

---

Apoyo y más: [GitHub Sponsors](https://github.com/sponsors/Ezra-Zhao) · [Gumroad — plantillas y cuadernos que uso](https://ezraflow28.gumroad.com) · [Ko-fi](https://ko-fi.com/ezra777zhao)

## 🇪🇸 Español

### La idea en una línea

Teléfono nuevo, lo enciendes… y el sistema te enseña anuncios antes que tus apps. Este proyecto los apaga usando **solo los interruptores públicos** que el propio sistema y las apps del fabricante ya traen: nada de desinstalar componentes del sistema, nada de tocar particiones. Lo que se suspende, se suspende con tu permiso y se restaura con un comando.

### Qué apaga y qué deja en paz

| Categoría | Ejemplos | Cómo se trata |
|---|---|---|
| Publicidad del sistema | Anuncios personalizados, seguimiento publicitario (OAID), servicios de recomendación inteligentes | Interruptores en los ajustes del sistema |
| Tendencias e información | Lista de tendencias al desplegar la búsqueda, noticias en la pantalla −1 (pantalla izquierda), feed del navegador | Interruptores en los ajustes de cada app; el navegador pasa a una página de inicio simple |
| Espacios promocionales | Carruseles, pantalla de apertura, actividades flotantes y «bienestar» con check-in en la tienda de apps | Interruptores en «gestión de servicios» de la tienda |
| Notificaciones de marketing | Canales «contenido y marketing» / «ofertas y actividades» de cada app | Se apagan **por canal**: en la misma app se quedan los avisos de pedidos, entregas, actualizaciones y alertas de clima severo |
| Componentes publicitarios | `com.miui.systemAdSolution` (Xiaomi), `com.opos.ads` (OPPO) | `pm suspend` (suspender, no desinstalar), solo con confirmación del dueño |
| Aplicaciones rápidas | Los «miniprogramas» que se abren al tocar un anuncio, sin instalar nada | Detección `quickapp`; se cierran con `quickapp off` |

**Lo que NO hace:** no usa `pm uninstall` ni `pm disable-user` (no desinstala ni inhabilita apps del sistema), no modifica la partición `system`, no instala módulos, no acepta términos de uso por ti (si aparece una pantalla de acuerdo, es «Cancelar» o «Más tarde») y no captura pantallas de cuentas ni de números de teléfono.

### Las cuatro formas de hacerlo

| Forma | Para quién | Qué necesitas | Cómo va |
|---|---|---|---|
| **1. Cliente de escritorio** | Quien no quiere tocar comandos | Mac (Apple Silicon o Intel) o Windows 10/11 + cable USB | Descargas el cliente del repo (versión actual v0.2.5), conectas el teléfono y sigues 5 pasos en pantalla: conectar → detectar (modelo, sistema, script, apps rápidas, componentes) → elegir qué apagar (los servicios vienen desmarcados por defecto) → ejecutar → terminar (te recuerda apagar el modo desarrollador). No necesita Python ni herramientas de IA |
| **2. Un agente de IA lo hace por ti** | Quien tiene ordenador y quiere cero esfuerzo | Ordenador + cable + un agente que ejecute comandos (Claude Code, Codex, Cursor, etc.) | Le pides que clone el repositorio, lea su `AGENTS.md` y te avise **antes de cada cambio**. Requiere activar el modo desarrollador y la depuración USB (el repo trae la guía con capturas) |
| **3. Una IA de chat te guía y tocas tú** | Quien solo tiene el teléfono | Un chat de IA cualquiera (ChatGPT, DeepSeek…) | Usas los textos listos de la carpeta `prompts/` del repo: el chat te dice qué tocar, pantalla a pantalla |
| **4. Manual, con listas por marca** | Quien quiere controlar cada paso | Solo el teléfono | Las listas de `docs/` del repo, una por marca, en el orden exacto de menús |

### La ruta por comandos (forma 2, para perfiles técnicos)

```bash
pip3 install -r requirements.txt

python3 tool/run.py devices                                   # qué teléfono hay, y si tiene script de modelo
python3 tool/run.py -s <serie> check                          # solo lectura: qué se puede apagar
python3 tool/run.py -s <serie> backup                         # foto del estado antes de tocar nada
python3 tool/run.py -s <serie> recipe                         # ejecuta el script de tu modelo
python3 tool/run.py -s <serie> chan-scan                      # lista los canales de notificación de marketing
python3 tool/run.py -s <serie> chan-off backups/<modelo>-<fecha>/channels.tsv
python3 tool/run.py -s <serie> quickapp                       # detecta apps rápidas; "quickapp off" las cierra
python3 tool/run.py -s <serie> finish                         # cierre y recordatorio de apagar el modo desarrollador
python3 tool/run.py -s <serie> dev-off --yes                  # último paso: apaga el modo desarrollador desde el PC (desconecta)
```

### Modelos probados (a 27 de octubre de 2026)

Un «script de modelo» es la receta automática de ese teléfono concreto: qué app abrir, qué textos tocar, qué apagar y qué dejar. Como las pantallas cambian con el modelo **y** con la versión del sistema, cada modelo tiene la suya.

| Marca | Modelo | Sistema | Estado | Canales de marketing |
|---|---|---|---|---|
| Honor | PNM-AN10 | MagicOS 10 | ✅ Script verificado en equipo real (repetir tarda ~4 min); lista manual ✅ | 26 |
| OnePlus | Ace 2 Pro (PJA110) | ColorOS 14 / Android 14 | Script con verificación parcial (personalización y espacios de la tienda, con relectura); lista parcial | 23 |
| OPPO | Find N6 (PLP120) | ColorOS 16 | Ruta verificada; recorrido completo pendiente; lista manual ✅ | 30 |
| OPPO | Find X10 Pro Max (PMX110) | ColorOS 17 | Lista manual ✅; sin script todavía | ✅ (lista) |
| OPPO | Find X9 Ultra (PMA120) | ColorOS 16 | ❌ Script pendiente: sus pantallas difieren del Find N6; lista parcial | 27 |
| OPPO | Find N3 Ed. Coleccionista (PHN110) | ColorOS 16 | ❌ Script pendiente; lista parcial | 27 |
| Xiaomi | 18 Pro Max (M154FF) | HyperOS 4 | ✅ Nueve tramos verificados en una ronda anterior; cambios de compatibilidad por re-verificar; lista manual ✅ | ✅ |
| vivo | X300 Ultra (V2547DA) | OriginOS 6 | Script añadido, pendiente de verificación en equipo real; lista manual ✅ | ✅ |

### Restaurar

- Paquetes suspendidos y canales de notificación: **un comando para cada cosa**, según la guía de restauración del repo (`docs/05`).
- Interruptores dentro de las apps: se vuelven a encender a mano, siguiendo la misma ruta de la lista de tu marca.
- Haz copia antes de empezar (el paso `backup` de arriba): es tu red de seguridad.

### Nota honesta

- Solo funciona con Android conectado por **ADB**. Los teléfonos con HarmonyOS nativo (conexión HDC) **no** están soportados por ahora.
- Si tu modelo o tu versión de sistema no coinciden con un script, el motor **salta** el paso que no encuentra: no toca a ciegas. Que tu marca aparezca en la tabla no significa que tu versión concreta esté adaptada.
- Tu modelo no está en la tabla: puedes correr la detección genérica igualmente, y el repo acepta scripts nuevos por PR (trae la guía para escribir el de tu modelo).
- El cliente de escritorio antiguo **no se actualiza solo**: si bajas una versión nueva, tus copias de seguridad se conservan.
- Todo se hace con ajustes públicos del sistema y de las apps del fabricante; las pantallas cambian con cada actualización. Haz copia primero y comprueba el resultado en tu teléfono: el responsable del resultado eres tú.

---

## 🇵🇹 Português

### A ideia em uma linha

Celular novo, você liga… e o sistema mostra anúncios antes dos seus apps. Este projeto os desliga usando **apenas os interruptores públicos** que o próprio sistema e os apps do fabricante já trazem: nada de desinstalar componentes do sistema, nada de mexer em partições. O que é suspenso, é suspenso com a sua permissão e volta com um comando.

### O que desliga e o que deixa em paz

| Categoria | Exemplos | Como é tratado |
|---|---|---|
| Publicidade do sistema | Anúncios personalizados, rastreamento publicitário (OAID), serviços de recomendação inteligentes | Interruptores nas configurações do sistema |
| Tendências e informação | Lista de tendências ao abrir a busca, notícias na tela −1 (tela da esquerda), feed do navegador | Interruptores nas configurações de cada app; o navegador passa a uma página inicial simples |
| Espaços promocionais | Carrosséis, tela de abertura, atividades flutuantes e «bem-estar» com check-in na loja de apps | Interruptores em «gestão de serviços» da loja |
| Notificações de marketing | Canais «conteúdo e marketing» / «ofertas e atividades» de cada app | Desligam-se **por canal**: no mesmo app ficam os avisos de pedidos, entregas, atualizações e alertas de clima severo |
| Componentes publicitários | `com.miui.systemAdSolution` (Xiaomi), `com.opos.ads` (OPPO) | `pm suspend` (suspender, não desinstalar), só com confirmação do dono |
| Aplicativos rápidos | Os «miniprogramas» que abrem ao tocar num anúncio, sem instalar nada | Detecção `quickapp`; fecham-se com `quickapp off` |

**O que NÃO faz:** não usa `pm uninstall` nem `pm disable-user` (não desinstala nem desabilita apps do sistema), não modifica a partição `system`, não instala módulos, não aceita termos de uso por você (se aparecer uma tela de acordo, é «Cancelar» ou «Mais tarde») e não captura telas de contas nem de números de telefone.

### As quatro formas de fazer

| Forma | Para quem | O que você precisa | Como funciona |
|---|---|---|---|
| **1. Cliente de desktop** | Quem não quer tocar em comandos | Mac (Apple Silicon ou Intel) ou Windows 10/11 + cabo USB | Você baixa o cliente do repo (versão atual v0.2.5), conecta o celular e segue 5 passos na tela: conectar → detectar (modelo, sistema, script, apps rápidos, componentes) → escolher o que desligar (os serviços vêm desmarcados por padrão) → executar → terminar (ele lembra de desligar o modo desenvolvedor). Não precisa de Python nem de ferramentas de IA |
| **2. Um agente de IA faz por você** | Quem tem computador e quer zero esforço | Computador + cabo + um agente que execute comandos (Claude Code, Codex, Cursor, etc.) | Você pede que ele clone o repositório, leia o `AGENTS.md` dele e avise **antes de cada mudança**. Exige ativar o modo desenvolvedor e a depuração USB (o repo traz o guia com capturas) |
| **3. Uma IA de chat guia e você toca** | Quem só tem o celular | Um chat de IA qualquer (ChatGPT, DeepSeek…) | Você usa os textos prontos da pasta `prompts/` do repo: o chat diz o que tocar, tela por tela |
| **4. Manual, com listas por marca** | Quem quer controlar cada passo | Só o celular | As listas de `docs/` do repo, uma por marca, na ordem exata dos menus |

### A rota por comandos (forma 2, para perfis técnicos)

```bash
pip3 install -r requirements.txt

python3 tool/run.py devices                                   # qual celular há, e se tem script de modelo
python3 tool/run.py -s <série> check                          # só leitura: o que dá para desligar
python3 tool/run.py -s <série> backup                         # foto do estado antes de mexer em qualquer coisa
python3 tool/run.py -s <série> recipe                         # executa o script do seu modelo
python3 tool/run.py -s <série> chan-scan                      # lista os canais de notificação de marketing
python3 tool/run.py -s <série> chan-off backups/<modelo>-<data>/channels.tsv
python3 tool/run.py -s <série> quickapp                       # detecta apps rápidos; "quickapp off" os fecha
python3 tool/run.py -s <série> finish                         # fechamento e lembrete de desligar o modo desenvolvedor
python3 tool/run.py -s <série> dev-off --yes                  # último passo: desliga o modo desenvolvedor pelo PC (desconecta)
```

### Modelos testados (em 27 de outubro de 2026)

Um «script de modelo» é a receita automática daquele celular concreto: qual app abrir, quais textos tocar, o que desligar e o que deixar. Como as telas mudam com o modelo **e** com a versão do sistema, cada modelo tem a sua.

| Marca | Modelo | Sistema | Estado | Canais de marketing |
|---|---|---|---|---|
| Honor | PNM-AN10 | MagicOS 10 | ✅ Script verificado em aparelho real (repetir leva ~4 min); lista manual ✅ | 26 |
| OnePlus | Ace 2 Pro (PJA110) | ColorOS 14 / Android 14 | Script com verificação parcial (personalização e espaços da loja, com releitura); lista parcial | 23 |
| OPPO | Find N6 (PLP120) | ColorOS 16 | Rota verificada; percurso completo pendente; lista manual ✅ | 30 |
| OPPO | Find X10 Pro Max (PMX110) | ColorOS 17 | Lista manual ✅; sem script ainda | ✅ (lista) |
| OPPO | Find X9 Ultra (PMA120) | ColorOS 16 | ❌ Script pendente: as telas diferem do Find N6; lista parcial | 27 |
| OPPO | Find N3 Ed. Colecionador (PHN110) | ColorOS 16 | ❌ Script pendente; lista parcial | 27 |
| Xiaomi | 18 Pro Max (M154FF) | HyperOS 4 | ✅ Nove trechos verificados numa rodada anterior; mudanças de compatibilidade por reverificar; lista manual ✅ | ✅ |
| vivo | X300 Ultra (V2547DA) | OriginOS 6 | Script adicionado, pendente de verificação em aparelho real; lista manual ✅ | ✅ |

### Restaurar

- Pacotes suspensos e canais de notificação: **um comando para cada coisa**, conforme o guia de restauração do repo (`docs/05`).
- Interruptores dentro dos apps: voltam a ligar à mão, seguindo a mesma rota da lista da sua marca.
- Faça backup antes de começar (o passo `backup` acima): é a sua rede de segurança.

### Nota honesta

- Só funciona com Android conectado por **ADB**. Celulares com HarmonyOS nativo (conexão HDC) **não** são suportados por enquanto.
- Se o seu modelo ou a sua versão de sistema não batem com um script, o motor **pula** o passo que não encontra: não toca às cegas. A sua marca aparecer na tabela não significa que a sua versão concreta esteja adaptada.
- Seu modelo não está na tabela: dá para rodar a detecção genérica mesmo assim, e o repo aceita scripts novos por PR (traz o guia para escrever o do seu modelo).
- O cliente de desktop antigo **não se atualiza sozinho**: se baixar uma versão nova, os seus backups são conservados.
- Tudo é feito com configurações públicas do sistema e dos apps do fabricante; as telas mudam a cada atualização. Faça backup primeiro e confira o resultado no seu celular: o responsável pelo resultado é você.

---

## 🇬🇧 English summary

One-page cheat sheet (Spanish + Portuguese) for **rddmwmddr/android-ad-cleaner** (3,000+ stars in its first 3 days, MIT): turn off system ads, trending lists, news feeds and marketing notifications on Chinese-brand Android phones (Xiaomi HyperOS, OPPO/OnePlus ColorOS, vivo OriginOS, Honor MagicOS) — no root, no unlock, no flashing, and reversible. The sheet covers what gets switched off and what deliberately stays (orders, deliveries, severe-weather alerts), the four ways to do it (desktop client, an AI agent over ADB, a chat AI guiding your taps, per-brand manual checklists), the full CLI route, the tested-models table with per-model script status, how to restore, and the honest limits (ADB only, no native HarmonyOS/HDC, per-model-and-version scripts skip steps they can't find). Original synthesis by the author; no text from the original project is reproduced.

**Author:** Ezra-Zhao · October 2026 · MIT License

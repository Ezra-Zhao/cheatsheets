# 🪟 Guía rápida: tiny11builder — un Windows 11 más ligero, hecho por ti (ES · PT)

Una sola página para usar **Tiny11 Builder** (de ntdevlabs): crear tu propio ISO de Windows 11 recortado a partir de la imagen oficial de Microsoft, con el flujo completo, qué quita cada modo y la lista de comprobación de después de instalar.

**Autor:** Guangyi Zhao · Octubre 2026

Proyecto original: https://github.com/ntdevlabs/tiny11builder (20.475 estrellas, consultado el 15 de octubre de 2026)

> **Nota de autoría:** esta guía es una síntesis original, redactada por el autor a partir de la documentación pública del proyecto y de su propio uso. No es una traducción ni una copia de la documentación oficial, y no es un proyecto oficial de ntdevlabs.
>
> **Sobre los ISO:** esta guía solo explica cómo usar la herramienta. El ISO de Windows se obtiene de Microsoft —la propia aplicación lo descarga de los servidores oficiales de Microsoft— y su uso y activación siguen las condiciones de Microsoft. Aquí no se ofrece ni se enlaza ningún ISO.

---


Apoyo y más: [GitHub Sponsors](https://github.com/sponsors/Ezra-Zhao) · [Gumroad — plantillas y cuadernos que uso](https://ezraflow28.gumroad.com) · [Ko-fi](https://ko-fi.com/ezra777zhao)

## 🇪🇸 Español

### Qué es

Tiny11 Builder es una aplicación nativa de Windows (interfaz WinUI) que toma una imagen oficial de Windows 11 y produce un ISO más pequeño y sin el software preinstalado que no quieres. Hay versiones **x64** (Intel/AMD) y **ARM64** (Windows on ARM). Los scripts de PowerShell originales siguen en el repositorio para quien los prefiera.

### El flujo completo

1. **Descarga la app** desde la página de *Releases* del proyecto, elige x64 o ARM64, **descomprime todo el ZIP** y abre `Tiny11Builder.exe`. Pedirá permisos de administrador: los necesita.
2. **Elige el modo** en la pantalla de bienvenida: Tiny11, Tiny11 Core o Custom (tabla siguiente).
3. **Selecciona el ISO.** La app puede descargar por ti la última imagen oficial de Microsoft (según tu arquitectura e idioma) o trabajar con un ISO local que ya tengas. Detecta el WIM/ESD y la edición; si hay Windows 11 Pro, lo selecciona por defecto.
4. **(Solo Custom)** Marca grupo por grupo qué se quita y qué se queda: apps preinstaladas, apps de sistema protegidas, características opcionales, paquetes, servicios, controladores y componentes WinSxS. Algunos elementos ofrecen «solo desactivar» en vez de eliminar.
5. **Ajusta la compilación.** El modo *Turbo* acelera el procesado de la imagen; hay opción de limpieza de componentes superados. Si una compilación se interrumpe después de confirmar o comprimir la imagen, puede reanudarse desde el progreso guardado.
6. **Compila y prueba.** La app genera el ISO. Antes de instalarlo en cualquier máquina real, **pruébalo en una máquina virtual**.

### Los tres modos

| Modo | Qué hace | Para quién |
|---|---|---|
| **Tiny11** | Quita las apps preinstaladas y las funciones no deseadas, **conservando** Windows Update, Defender y la recuperación (WinRE) | El modo normal: PC principal y portátiles viejos |
| **Tiny11 Core** | Recorta mucho más: elimina WinRE y el almacén de componentes, desactiva Defender y Windows Update | Solo máquinas virtuales de prueba. **Core no se puede actualizar ni reparar, y no hay vuelta atrás** |
| **Custom** | Tú eliges elemento por elemento; empieza sin nada marcado | Cuando sabes exactamente qué quieres fuera (o dentro) |

### Qué se quita y qué se conserva (modo Tiny11)

| Se quita | Se conserva |
|---|---|
| Apps preinstaladas de Microsoft y de terceros | Windows Update (puedes seguir actualizando y desinstalar actualizaciones) |
| Edge y WebView2, binarios de OneDrive | Microsoft Defender |
| Ajustes de comprobación de hardware de la imagen | Entorno de recuperación (WinRE) |
| Almacenamiento reservado y ajustes de cifrado automático | Microsoft Store y los runtimes compartidos (VC++, .NET) |

En Core se elimina además el almacén de componentes (WinSxS) y WinRE, y se desactivan Update y Defender. La app te obliga a aceptar un aviso explícito antes de compilar en Core: hazle caso.

### Lista de comprobación después de instalar

- [ ] El ISO arrancó y se instaló **primero en una VM**; la máquina real va después.
- [ ] Windows está activado con **tu licencia válida** de siempre (la herramienta no cambia nada de licencias).
- [ ] Abre Microsoft Store y **actualiza Winget** antes de instalar programas: en las imágenes recortadas puede venir desactualizado.
- [ ] Revisa Ajustes: pueden quedar restos visuales de Edge en algunas pantallas aunque la app esté eliminada.
- [ ] Vigila unos días si reaparecen Outlook o Dev Home tras alguna actualización: es un problema conocido y recurrente.
- [ ] Si compilaste en **Core**: esta instalación no recibirá actualizaciones ni se podrá reparar. Nada importante debe depender de ella.
- [ ] Guarda el ISO original de Microsoft y tu ISO generado por separado: si algo falla, el original es tu red de seguridad.

### ⚠️ Errores típicos

- **Instalar Core en el PC principal.** Sin Update, sin Defender y sin recuperación no es un sistema para trabajar: es un sistema para experimentar.
- **Descargar un «tiny11» ya hecho de un foro.** Pierdes la única garantía del proceso: que la imagen sale de un ISO oficial de Microsoft pasado por una herramienta cuyo código puedes leer. Genera siempre el tuyo.
- **Saltarse la VM.** Los elementos «protegidos» en modo Custom pueden romper Windows; el propio proyecto lo advierte. La VM es donde se rompe sin consecuencias.

---

## 🇵🇹 Português

### O que é

O Tiny11 Builder é um aplicativo nativo de Windows (interface WinUI) que pega uma imagem oficial do Windows 11 e produz um ISO menor, sem o software pré-instalado que você não quer. Há versões **x64** (Intel/AMD) e **ARM64** (Windows on ARM). Os scripts de PowerShell originais continuam no repositório para quem preferir.

### O fluxo completo

1. **Baixe o app** na página de *Releases* do projeto, escolha x64 ou ARM64, **extraia o ZIP inteiro** e abra o `Tiny11Builder.exe`. Ele vai pedir permissão de administrador: ele precisa dela.
2. **Escolha o modo** na tela de boas-vindas: Tiny11, Tiny11 Core ou Custom (tabela abaixo).
3. **Selecione o ISO.** O app pode baixar para você a imagem oficial mais recente da Microsoft (conforme sua arquitetura e idioma) ou trabalhar com um ISO local que você já tenha. Ele detecta o WIM/ESD e a edição; se houver Windows 11 Pro, ele é selecionado por padrão.
4. **(Só no Custom)** Marque grupo por grupo o que sai e o que fica: apps pré-instalados, apps de sistema protegidos, recursos opcionais, pacotes, serviços, drivers e componentes WinSxS. Alguns itens oferecem «só desativar» em vez de remover.
5. **Ajuste a compilação.** O modo *Turbo* acelera o processamento da imagem; há opção de limpeza de componentes substituídos. Se uma compilação for interrompida depois de confirmar ou comprimir a imagem, dá para retomar do progresso salvo.
6. **Compile e teste.** O app gera o ISO. Antes de instalar em qualquer máquina de verdade, **teste numa máquina virtual**.

### Os três modos

| Modo | O que faz | Para quem |
|---|---|---|
| **Tiny11** | Remove os apps pré-instalados e os recursos indesejados, **mantendo** Windows Update, Defender e a recuperação (WinRE) | O modo normal: PC principal e notebooks antigos |
| **Tiny11 Core** | Corta muito mais: remove o WinRE e o repositório de componentes, desativa Defender e Windows Update | Só máquinas virtuais de teste. **O Core não pode ser atualizado nem reparado, e não tem volta** |
| **Custom** | Você escolhe item por item; começa sem nada marcado | Quando você sabe exatamente o que quer fora (ou dentro) |

### O que sai e o que fica (modo Tiny11)

| Sai | Fica |
|---|---|
| Apps pré-instalados da Microsoft e de terceiros | Windows Update (você continua atualizando e pode desinstalar atualizações) |
| Edge e WebView2, binários do OneDrive | Microsoft Defender |
| Ajustes de verificação de hardware da imagem | Ambiente de recuperação (WinRE) |
| Armazenamento reservado e ajustes de criptografia automática | Microsoft Store e os runtimes compartilhados (VC++, .NET) |

No Core saem também o repositório de componentes (WinSxS) e o WinRE, e Update e Defender são desativados. O app obriga você a aceitar um aviso explícito antes de compilar no Core: leve a sério.

### Lista de verificação depois de instalar

- [ ] O ISO foi iniciado e instalado **primeiro numa VM**; a máquina de verdade vem depois.
- [ ] O Windows está ativado com **a sua licença válida** de sempre (a ferramenta não muda nada de licenças).
- [ ] Abra a Microsoft Store e **atualize o Winget** antes de instalar programas: nas imagens enxutas ele pode vir desatualizado.
- [ ] Confira as Configurações: podem restar vestígios visuais do Edge em algumas telas mesmo com o app removido.
- [ ] Fique de olho por alguns dias se o Outlook ou o Dev Home reaparecem depois de alguma atualização: é um problema conhecido e recorrente.
- [ ] Se você compilou no **Core**: esta instalação não vai receber atualizações nem poderá ser reparada. Nada importante deve depender dela.
- [ ] Guarde o ISO original da Microsoft e o seu ISO gerado separados: se algo falhar, o original é a sua rede de segurança.

### ⚠️ Erros típicos

- **Instalar o Core no PC principal.** Sem Update, sem Defender e sem recuperação não é um sistema para trabalhar: é um sistema para experimentar.
- **Baixar um «tiny11» pronto de um fórum.** Você perde a única garantia do processo: a imagem sair de um ISO oficial da Microsoft passado por uma ferramenta cujo código você pode ler. Gere sempre o seu.
- **Pular a VM.** Os itens «protegidos» no modo Custom podem quebrar o Windows; o próprio projeto avisa. A VM é onde pode quebrar sem consequências.

---

## 🇬🇧 English summary

One-page cheat sheet (Spanish + Portuguese) for **tiny11builder** (ntdevlabs): the WinUI app that builds a smaller Windows 11 ISO from an official Microsoft image. Covers the full six-step flow, the three modes (Tiny11 / Tiny11 Core / Custom) with a remove-vs-keep table, the post-install checklist (VM first, activation with your own license, Winget update, known leftovers), and the typical mistakes — above all, never install Core on a main machine. The guide explains the tool only; ISOs come from Microsoft and no ISO is distributed. Original synthesis by the author from the project's public documentation; not an official ntdevlabs document and not a translation.

**Author:** Guangyi Zhao · October 2026 · MIT License

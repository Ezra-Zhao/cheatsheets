# VibeVoice 速查表 | VibeVoice Cheatsheet | Guía rápida de VibeVoice

**能一次生成 90 分钟四人播客的开源语音模型 —— 但官方已把 TTS 代码下架，先看诚实标注区再动手**

> 一页看懂微软的 VibeVoice：一个开源语音 AI 模型家族，靠 7.5 Hz 超低帧率的连续语音 tokenizer 加「LLM 理解文本＋扩散头生成声学细节」的 next-token diffusion 架构，把长文本一次读成自然的长音频。家族三条线：长篇多说话人 TTS（1.5B，单次最长约 90 分钟、最多 4 个说话人）、实时流式 TTS（Realtime-0.5B，边输文本边出声）、长音频 ASR（7B，60 分钟一遍转写、自带说话人分离与时间戳）。先说清现状：2025-09-05 微软因滥用问题把 TTS 代码从官方仓下架，本页把还能用什么、不能用什么写明白，不给你画饼。

- 上游项目：[microsoft/VibeVoice](https://github.com/microsoft/VibeVoice)（2026-11-07 实测 56,626 ★ / 6,376 forks，MIT；TTS 技术报告 arXiv:2508.19205，ICLR 2026 Oral；ASR 技术报告 arXiv:2601.18184）
- 平台：Python＋PyTorch（GPU 推理为主；ASR 另有 BitNet CPU 版）；权重在 Hugging Face（microsoft 集合）
- 本页结构：中文主文 → English → Español → Português

---

Apoyo y más: [GitHub Sponsors](https://github.com/sponsors/Ezra-Zhao) · [Gumroad — plantillas y cuadernos que uso](https://ezraflow28.gumroad.com) · [Ko-fi](https://ko-fi.com/ezra777zhao)

## 它是什么、不是什么

| 是 | 不是 |
|---|---|
| 一个语音模型家族：TTS（长篇多说话人＋实时流式）与 ASR（长音频结构化转写）共用同一套 7.5 Hz tokenizer 思路 | 不是一个开箱即用的产品：官方定位是研究框架，原仓明说不建议未经进一步测试就用于商业或真实场景 |
| 长篇是真长：TTS-1.5B 上下文 64K、单次生成约 90 分钟、4 个说话人全程音色与语义连贯 | 不是任意克隆谁的声音都行：模型卡明列禁止用途 —— 未经明确同意的声音冒充、造假信息、实时变声一律在禁止之列 |
| ASR 线仍在活跃维护：已进 Hugging Face Transformers 正式版、Azure AI Foundry Labs，有流式版与 CPU 版 | TTS 线官方代码已下架（2025-09-05，滥用原因）：官方仓的 TTS 安装与使用一节现在只有一句「Disabled due to widespread misuse」 |
| 生成音频自带 AI 声明与水印（模型卡口径：可闻的 AI 生成声明＋不可感知的来源水印） | 不是没有水印就能随便发的素材：分享 AI 生成内容时应主动披露，这是原仓的明确要求 |

## 模型选型表（先选对线再装）

| 模型 | 干什么 | 关键规格 | 现状（2026-11-07 核） |
|---|---|---|---|
| VibeVoice-TTS-1.5B | 长篇多说话人 TTS（播客首选） | 64K 上下文、单次约 90 分钟、最多 4 说话人、英/中、底座 Qwen2.5-1.5B | 权重在 HF 公开（microsoft/VibeVoice-1.5B）；官方推理代码已下架，在线试玩 Disabled |
| VibeVoice-Large | 同上、更稳 | 32K 上下文、约 45 分钟 | 权重 Disabled，未公开可下 |
| VibeVoice-Realtime-0.5B | 实时流式 TTS | 单说话人、流式文本输入、首包发声约 200–300ms（官方两处口径）、8K 上下文约 10 分钟音频、英文为主 | 代码与权重都在，Colab 可试；另有 9 语种实验音色＋11 个英文风格音色 |
| VibeVoice-ASR-7B | 长音频转写 | 60 分钟单遍处理、输出 Who/When/What 结构化结果、可给热词（hotwords）、50+ 语种 | 权重在 HF（microsoft/VibeVoice-ASR）；已进 Transformers；有微调代码与 vLLM 推理 |
| VibeVoice-ASR-Streaming | 流式转写 | 边收音频边出字、每块一块出、支持热词、10 语种 | 2026-09-03 发布，文档与权重在官方仓/集合 |
| VibeVoice-ASR-BitNet | CPU 上跑 ASR | 异构量化把模型从 4.62 GB 压到 1.58 GB、3+ CPU 线程实时（RTF < 1）、不用 GPU | 独立仓 microsoft/VibeASR.cpp |

## 实时版（Realtime-0.5B）安装与推理卡 —— 现在就能跑通的一条

官方推荐用 NVIDIA 深度学习容器管 CUDA 环境（NGC PyTorch 24.07 / 24.10 / 24.12 已验证）：

```bash
git clone https://github.com/microsoft/VibeVoice.git
cd VibeVoice/
pip install -e .[streamingtts]

# 方式一：起实时 WebSocket 演示
python demo/vibevoice_realtime_demo.py --model_path microsoft/VibeVoice-Realtime-0.5B

# 方式二：从文本文件直接推理（demo/text_examples/ 有示例文本）
python demo/realtime_model_inference_from_file.py --model_path microsoft/VibeVoice-Realtime-0.5B --txt_path demo/text_examples/1p_vibevoice.txt --speaker_name Carter

# 可选：下载实验性多语种音色后再跑
bash demo/download_experimental_voices.sh
```

- 音色是**内嵌格式**的预置音色文件（如 en-Carter_man），`--speaker_name` 填名字（如 Carter）；这是官方为压深伪造风险与首包延迟特意定的 —— 想要自定义音色需联系官方团队，不像 1.5B 那样自己塞参考音频。
- 官方实测 T4 / Mac M4 Pro 可达实时；更弱的设备要另测。网络延迟会让实际听到声音的时间超过约 300ms 的首包生成延迟。
- 输入注意：不支持读代码、公式与生僻符号，先把文本清洗成可读文本；三个词以内的极短输入稳定性会变差。

## 长篇版（TTS-1.5B）用法卡 —— 权重还在、官方代码已下架

- **脚本格式**（发布期官方示例口径）：逐行写 `Speaker 1:`、`Speaker 2:` …… 最多 4 个说话人，每人配一段参考音频（voice prompt）定音色；文本就是对话稿，一次生成整集。
- **参数口径（待核）**：发布期推理代码里的关键旋钮是扩散的 CFG 强度（cfg_scale，原代码默认 1.3 为社区镜像流传口径）与采样步数；官方代码下架后无从在官方源复核，照社区镜像跑时以镜像仓代码实际默认值为准，别照本页数字硬填。
- **中文避坑（官方 Tips，至今有效）**：中文合成偶有不稳 —— 中文文本也用英文标点（最好只用逗号与句号）；语速太快时把文本拆成同一说话人的多轮；中文引号等特殊字符可能引发发音问题；中文训练数据远少于英文，发音错误要预留返工。
- **随机 BGM**：模型可能自发带出背景音乐或音效（官方称之为内容感知的「彩蛋」，不可直接控制）—— 参考音频带 BGM、或文本出现 "Welcome to" 一类开场词时更容易触发；做正经播客要逐段试听验收。
- **现状提醒**：HF 上的 1.5B 权重仍公开可下（2026-11-07 核，累计下载约 21 万次），但官方仓不再提供 TTS 推理代码与试玩；网上流传的是社区镜像/分叉，来源与安全性自担，下载前先看仓。

## ASR 线速记

- 一次喂最长 60 分钟音频（64K 上下文），一次出齐「谁、何时、说了什么」；给它热词表（人名、术语、背景信息）能显著改善专有名词识别。
- 玩法入口齐全：在线 Playground（aka.ms/vibevoice-asr）、Transformers 直接加载、vLLM 加速推理、微调代码、流式版；没 GPU 就用 BitNet CPU 版（独立仓 VibeASR.cpp）。

## 显存与硬件口径（官方未给统一数字，以下为社区实测口径、待核）

| 模型 | 社区口径显存（bf16 推理） | 备注 |
|---|---|---|
| Realtime-0.5B | 约 2–4 GB 可跑 | 官方实测 T4（16 GB）与 Mac M4 Pro 可实时；CPU 版不在此列 |
| TTS-1.5B | 约 8 GB 级别可跑通，长生成吃上下文 | 90 分钟生成时 KV 与声学序列都很长，显存与时长随生成长度涨 |
| ASR-7B | 约 16 GB 起步 | 或走 vLLM；无 GPU 改用 BitNet CPU 版（模型 1.58 GB、内存口径待核） |

这张表是社区经验值、不是官方承诺（证据等级 C，待核）：你的卡、精度与生成长度不同，数字会变，先小样本试跑再放大。

## 诚实标注区（这一栏是这张速查的命）

- **TTS 代码下架是事实、不是谣言**：2025-09-05 微软在官方仓写明 —— 发布后发现与声明用途不符的使用，按负责任 AI 原则移除了 VibeVoice-TTS 代码；官方文档的安装与使用一节至今仍是「Disabled due to widespread misuse」。本页因此不提供任何「绕过下架」的指引；社区镜像用不用、风险自担，本页只如实标注现状。
- **深伪造红线（模型卡原文口径）**：未经本人明确录音同意的声音克隆、把合成音频冒充真人真事、电话/视频会议里的实时变声 —— 全部在禁止用途之列。生成音频内嵌 AI 声明与来源水印，就是冲着这个风险来的；拿它做声音克隆类内容前，先把授权拿到手。
- **只支持英、中，别硬扩**：TTS 官方口径只有英文与中文（其他语种输出不可预期）；Realtime 版更是英文为主，9 语种实验音色官方明说未充分测试、谨慎使用。跨语种迁移是涌现能力、不稳定，可能要多次采样才有一次能用 —— 这是原仓 FAQ 的原话口径。
- **它不会的东西**：不生成背景噪声、音乐与音效（BGM 是不可控的自发行为、不算功能）、不处理重叠说话、不做文本归一化（数字与符号怎么读靠模型自己悟，边角情况会翻车）。
- **势头数据**：56,626 ★ / 6,376 forks（2026-11-07 原仓实测，证据 A）；重心已明显转到 ASR 线（2026 年内连发 Transformers 集成、Foundry Labs 上线、流式版与 BitNet 版），押注 TTS 线的人要意识到官方维护重心在哪。

---

## English (summary)

VibeVoice (56,626 stars / 6,376 forks as of 2026-11-07, MIT; TTS report arXiv:2508.19205, ICLR 2026 Oral) is Microsoft's family of open-source frontier voice models built on continuous speech tokenizers running at an ultra-low 7.5 Hz frame rate, with an LLM (Qwen2.5) understanding the text and a diffusion head generating acoustic detail (next-token diffusion). Three lines: long-form multi-speaker TTS (1.5B: 64K context, up to ~90 minutes and 4 speakers in one pass, English and Chinese), real-time streaming TTS (Realtime-0.5B: single speaker, streaming text input, ~200–300 ms to first sound, ~10 minutes per pass), and long-form ASR (7B: 60 minutes in a single pass, structured Who/When/What output, custom hotwords, 50+ languages; plus a streaming variant and a BitNet CPU edition, 1.58 GB, real-time on 3+ CPU threads).

The runnable path today is Realtime-0.5B: `git clone` the repo, `pip install -e .[streamingtts]`, then `python demo/vibevoice_realtime_demo.py --model_path microsoft/VibeVoice-Realtime-0.5B` for the websocket demo, or `demo/realtime_model_inference_from_file.py` with `--speaker_name Carter` for file inference. Its voices are embedded presets (a deliberate anti-deepfake, low-latency choice); custom voices require contacting the team. The ASR line is actively maintained — it is in Hugging Face Transformers, on Azure AI Foundry Labs, and supports vLLM inference and finetuning.

Honest notes, starting with the big one: on 2025-09-05 Microsoft removed the VibeVoice-TTS code from the official repo after misuse, and the TTS installation/usage section still reads "Disabled due to widespread misuse". The 1.5B weights remain public on Hugging Face, and the release-era workflow (a script of `Speaker N:` lines, one voice-prompt clip per speaker, a CFG-scale knob) survives in community mirrors — use them at your own risk; exact parameter defaults are unverified against any current official source. The model card bans voice impersonation without explicit recorded consent, disinformation, and real-time voice conversion; generated audio embeds an audible AI disclaimer and a provenance watermark. Officially the TTS models support English and Chinese only, Chinese synthesis has known instability (use English punctuation, split fast passages into multiple turns), background music may appear spontaneously and cannot be controlled, and Microsoft does not recommend commercial or real-world use without further testing.

---

## Español (guía rápida — traducción de estudio, pendiente de revisión por un hablante nativo)

**El modelo de voz de código abierto capaz de generar un pódcast de 90 minutos con cuatro voces — pero Microsoft ya retiró el código TTS oficial; lee primero las notas honestas.**

VibeVoice (56.626 estrellas / 6.376 forks a 7 de noviembre de 2026, MIT; informe TTS arXiv:2508.19205, Oral en ICLR 2026) es la familia de modelos de voz de Microsoft basada en tokenizadores continuos de voz a una tasa ultrabaja de 7,5 Hz, con un LLM (Qwen2.5) que entiende el texto y una cabeza de difusión que genera el detalle acústico. Tres líneas: TTS largo multihablante (1.5B: contexto de 64K, hasta ~90 minutos y 4 hablantes de una vez, inglés y chino), TTS en tiempo real (Realtime-0.5B: un solo hablante, entrada de texto en streaming, ~200–300 ms hasta el primer sonido, ~10 minutos por pasada) y ASR de audio largo (7B: 60 minutos en una sola pasada, salida estructurada quién/cuándo/qué, palabras clave personalizables, más de 50 idiomas; además una variante en streaming y una edición BitNet para CPU de 1,58 GB, en tiempo real con 3 o más hilos).

La vía que hoy funciona es Realtime-0.5B: clona el repositorio, `pip install -e .[streamingtts]` y luego `python demo/vibevoice_realtime_demo.py --model_path microsoft/VibeVoice-Realtime-0.5B`, o `demo/realtime_model_inference_from_file.py` con `--speaker_name Carter`. Sus voces son preajustes integrados (una decisión deliberada contra los deepfakes y por la baja latencia); las voces personalizadas requieren contactar al equipo. La línea ASR sigue en mantenimiento activo: está en Hugging Face Transformers, en Azure AI Foundry Labs, y admite inferencia con vLLM y ajuste fino.

Notas honestas, empezando por la mayor: el 5 de septiembre de 2025 Microsoft retiró el código de VibeVoice-TTS del repositorio oficial tras detectar usos indebidos, y la sección de instalación y uso de TTS sigue diciendo «Disabled due to widespread misuse». Los pesos 1.5B siguen públicos en Hugging Face, y el flujo de la época (un guion con líneas `Speaker N:`, un clip de voz de referencia por hablante, un parámetro de escala CFG) sobrevive en espejos de la comunidad — úsalos bajo tu responsabilidad; los valores exactos no están verificados contra ninguna fuente oficial actual. La tarjeta del modelo prohíbe la suplantación de voz sin consentimiento explícito grabado, la desinformación y la conversión de voz en tiempo real; el audio generado incorpora un aviso audible de IA y una marca de agua de procedencia. Oficialmente, el TTS solo admite inglés y chino, la síntesis en chino tiene inestabilidad conocida (usa puntuación inglesa y divide los pasajes rápidos en varios turnos), puede aparecer música de fondo espontánea que no se puede controlar, y Microsoft no recomienda su uso comercial ni en el mundo real sin más pruebas.

---

## Português (guia rápido — tradução de estudo, aguardando revisão de um falante nativo)

**O modelo de voz de código aberto capaz de gerar um podcast de 90 minutos com quatro vozes — mas a Microsoft já retirou o código TTS oficial; leia primeiro as notas honestas.**

O VibeVoice (56.626 estrelas / 6.376 forks em 7 de novembro de 2026, MIT; relatório TTS arXiv:2508.19205, Oral na ICLR 2026) é a família de modelos de voz da Microsoft baseada em tokenizadores contínuos de voz a uma taxa ultrabaixa de 7,5 Hz, com um LLM (Qwen2.5) que entende o texto e uma cabeça de difusão que gera o detalhe acústico. Três linhas: TTS longo com vários falantes (1.5B: contexto de 64K, até ~90 minutos e 4 falantes de uma vez, inglês e chinês), TTS em tempo real (Realtime-0.5B: um único falante, entrada de texto em streaming, ~200–300 ms até o primeiro som, ~10 minutos por passada) e ASR de áudio longo (7B: 60 minutos numa única passada, saída estruturada quem/quando/o quê, palavras-chave personalizáveis, mais de 50 idiomas; além de uma variante em streaming e uma edição BitNet para CPU de 1,58 GB, em tempo real com 3 ou mais threads).

O caminho que funciona hoje é o Realtime-0.5B: clone o repositório, `pip install -e .[streamingtts]` e depois `python demo/vibevoice_realtime_demo.py --model_path microsoft/VibeVoice-Realtime-0.5B`, ou `demo/realtime_model_inference_from_file.py` com `--speaker_name Carter`. Suas vozes são predefinições embutidas (uma decisão deliberada contra deepfakes e pela baixa latência); vozes personalizadas exigem contato com a equipe. A linha ASR segue em manutenção ativa: está no Hugging Face Transformers, no Azure AI Foundry Labs, e aceita inferência com vLLM e ajuste fino.

Notas honestas, começando pela maior: em 5 de setembro de 2025 a Microsoft retirou o código do VibeVoice-TTS do repositório oficial após detectar usos indevidos, e a seção de instalação e uso do TTS continua dizendo «Disabled due to widespread misuse». Os pesos 1.5B seguem públicos no Hugging Face, e o fluxo da época (um roteiro com linhas `Speaker N:`, um clipe de voz de referência por falante, um parâmetro de escala CFG) sobrevive em espelhos da comunidade — use-os por sua conta e risco; os valores exatos não estão verificados em nenhuma fonte oficial atual. O cartão do modelo proíbe a imitação de voz sem consentimento explícito gravado, a desinformação e a conversão de voz em tempo real; o áudio gerado embute um aviso audível de IA e uma marca d'água de procedência. Oficialmente, o TTS só aceita inglês e chinês, a síntese em chinês tem instabilidade conhecida (use pontuação inglesa e divida trechos rápidos em vários turnos), pode surgir música de fundo espontânea que não dá para controlar, e a Microsoft não recomenda uso comercial nem no mundo real sem mais testes.

---

## 来源与声明

- 灵感来源 / Source / Fuente / Fonte: [microsoft/VibeVoice](https://github.com/microsoft/VibeVoice)（权重：Hugging Face microsoft 集合；TTS 报告 arXiv:2508.19205；ASR 报告 arXiv:2601.18184）
- 本仓是个人学习整理：内容用我自己的话总结自上游公开文档，不搬运原文；模型规格、命令与现状以 2026-11-07 的上游 README、各模型 docs 与 HF 模型卡为准。显存表与 TTS-1.5B 参数口径为社区经验值、已在正文标注待核；TTS 官方代码下架状态以同日官方仓为准，上游变动后请以官方页面为最终依据。
- 声音合成涉及真人授权与披露义务：只用有权使用的声音素材，发布时披露 AI 生成。本页不提供绕过官方下架或限制的指引。
- 西语、葡语部分为学习译稿，待母语校对。Las secciones en español y portugués son traducciones de estudio pendientes de revisión nativa.
- License: MIT © 2026 Guangyi Zhao

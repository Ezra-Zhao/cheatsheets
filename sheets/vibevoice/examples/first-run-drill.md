# 第一次跑通演练 | First VibeVoice drill: run the realtime path, then judge the long-form path

先跑现在官方还完整支持的那条线，顺序别乱（先实时版验链路，再决定要不要碰长篇版）：

1. **装环境**：官方推荐 NVIDIA 深度学习容器（NGC PyTorch 24.07 / 24.10 / 24.12 已验证）；本地装也行，`git clone https://github.com/microsoft/VibeVoice.git && cd VibeVoice && pip install -e .[streamingtts]`。没 NVIDIA 卡就先用官方 Colab（Realtime 版有现成 notebook）验手感。
2. **文件推理先行**：`python demo/realtime_model_inference_from_file.py --model_path microsoft/VibeVoice-Realtime-0.5B --txt_path demo/text_examples/1p_vibevoice.txt --speaker_name Carter` —— 先用官方示例文本与预置音色 Carter 出一段声，确认权重下载、推理、落盘三步都通。
3. **换自己的文本**：把 txt 换成你自己的三五句英文稿再跑一次。注意清洗：代码、公式、生僻符号先去掉（官方明说不支持读）；三个词以内的极短句别拿来验，稳定性差是已知现象、不是你装错了。
4. **再试流式演示**：`python demo/vibevoice_realtime_demo.py --model_path microsoft/VibeVoice-Realtime-0.5B`，边打字边听首包延迟。官方实测 T4 / Mac M4 Pro 可实时，你的设备慢于实时也属正常，先记录数字。
5. **长篇版先做判断、别急着装**：TTS-1.5B 的权重在 Hugging Face 还公开，但官方推理代码已于 2025-09-05 下架。真要跑，只能用社区镜像 —— 先看镜像仓的维护时间与代码，再在隔离环境里试；脚本是 `Speaker N:` 逐行对话格式、每人一段参考音频。中文稿记得用英文标点、长段拆成同一说话人的多轮。
6. **验收与红线**：逐段试听，专挑三样毛病 —— 随机冒出的 BGM、中文发音错、语速失控，记下出现率再决定能不能用于正经内容。红线只有一条：参考音频只能用你有权使用的声音（本人或已授权），发布时披露 AI 生成；未经同意克隆真人声音在模型卡的禁止之列，不许碰。

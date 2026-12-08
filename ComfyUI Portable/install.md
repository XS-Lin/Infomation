# インストール #

## ダウンロード ##

[ComfyUI Portable のダウンロード](https://docs.comfy.org/ja/installation/comfyui_portable_windows)
[github ComfyUI release](https://github.com/Comfy-Org/ComfyUI/releases)
[github ComfyUI Installing](https://github.com/Comfy-Org/ComfyUI?tab=readme-ov-file#installing)

## 基本設定 ##

[ComfyUI-Manager のインストール](https://docs.comfy.org/ja/manager/install)

~~~powershell
cd D:\comfyui_20261116\ComfyUI_windows_portable_nvidia\ComfyUI_windows_portable
.\python_embeded\python.exe -m pip install -r ComfyUI\manager_requirements.txt
.\python_embeded\python.exe -s ComfyUI\main.py --windows-standalone-build --enable-manager
pause
~~~

## Models ##

### MiniMax-H3-Image ###

- [Hearthscale/MiniMax-H3-Image-GGUF](https://huggingface.co/Hearthscale/MiniMax-H3-Image-GGUF)
  - minimax_h3_image_pruned-Q8_0.gguf
  - minimax_h3_image_pruned-Q5_K_M.gguf
- [Comfy-Org VAE](https://huggingface.co/Comfy-Org/MiniMax-H3-Image/tree/main/vae)
  - minimax_h3_image_vae_fp16.safetensors
- [leejet Text encoder](https://huggingface.co/leejet/MiniMax-H3-GGUF)
  - minimax_h3_fl2va_pruned-Q4_K_M.gguf
  - minimax_h3_ref2va_pruned-Q4_K_M.gguf
  - qwen3vl_32b_minimax_h3-Q4_K_M.gguf
  - qwen3vl_32b_minimax_h3-Q2_K_M.gguf

### MiniMax-H3 ###

- [Comfy-Org/MiniMax-H3](https://huggingface.co/Comfy-Org/MiniMax-H3)

### Sulphur-3 ###

- [SulphurAI/Sulphur-3](https://huggingface.co/SulphurAI/Sulphur-3/tree/main)
  - MiniMax-H3をベースとしたコミュニティ微調整モデル
  - [インストール説明記事（非公式、中国語）](https://www.freedidi.com/26167.html)
  - s3_raw_w4a8.safetensors -> メイン（量子化モデル）
  - S3_ComfyUI.zip -> カスタマイズノードを指定場所に配置
    - デスクトップの場合： Comfy-Desktop\ComfyUI-Installs\ComfyUI\ComfyUI\custom_nodes\
    - ポータブルの場合： ComfyUI_windows_portable_nvidia\ComfyUI_windows_portable\ComfyUI\custom_nodes\
  - s3_corrector.safetensors -> LoadH3Corrector を指定場所に配置(h3_correctorsがなければ作成)
    - ComfyUI_windows_portable_nvidia\ComfyUI_windows_portable\ComfyUI\models\h3_correctors\
  - [JoaoZaokk/10Eros-Max-beta6-W4A8-ConvRot](https://huggingface.co/JoaoZaokk/10Eros-Max-beta6-W4A8-ConvRot/tree/main/text_encoders?not-for-all-audiences=true)
    - qwen3vl_32b_minimax_h3_w4a8_int8down.safetensors -> テキストエンコーダー(非検閲) を指定場所に配置
      - ComfyUI_windows_portable_nvidia\ComfyUI_windows_portable\ComfyUI\models\text_encoders\

### P-H3-Image ###



### 音声 ###

- Irodori-TTS
  - [Aratako/Irodori-TTS-v4-Large](https://huggingface.co/Aratako/Irodori-TTS-v4-Large)
  - [phasefield-audio/Irodori-TTS-v4.1-Anime](https://huggingface.co/phasefield-audio/Irodori-TTS-v4.1-Anime)
  - [【ComfyUI】PromptDirector(GUI)にIrodori-TTS v4.1-Animeを統合！MiniMax H3の日本語音声を改善](https://www.hkmc-ailab.com/minimax-h3-promptdirector-irodori-tts/)

## Workflows ##

- [Comfy-Org MiniMax H3 Image](https://huggingface.co/Comfy-Org/MiniMax-H3-Image)
  - 配置
    - models/diffusion_models/minimax_h3_image_pruned_int8_convrot.safetensors
    - models/text_encoders/qwen3.5_9b_w4a8_gptq.safetensors
    - models/text_encoders/qwen3vl_32b_minimax_h3_int8_convrot.safetensors
    - models/text_encoders/qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors
    - models/vae/minimax_h3_image_vae_fp16.safetensors
  - サンプルワークフロー
    - [MiniMax-H3-Image: Image Edit](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/image_minimax_h3_image_edit.json)
    - [MiniMax-H3-Image: Text to Image](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/image_minimax_h3_image_t2i.json)
- [Comfy-Org/MiniMax-H3](https://huggingface.co/Comfy-Org/MiniMax-H3)
  - T2VA Text-to-video
  - I2VA First-frame image-to-video
  - Ref2VA Multimodal reference-to-video (video + audio)
  - [skills to improve prompt](https://github.com/MiniMax-AI/MiniMax-H3/tree/main/skills)
- [vyrekai/minimax-h3-image-comfyui-workflows](https://huggingface.co/vyrekai/minimax-h3-image-comfyui-workflows)
  - minimax_h3_image_16gb_vram.json
    - minimax_h3_image_pruned_int8_convrot.safetensors
    - qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors
    - qwen3.5_9b_w4a8_gptq.safetensors
    - minimax_h3_image_vae_fp16.safetensors
- [github ComfyUI-MiniMaxH3-Easy](https://github.com/nkxx188/ComfyUI-MiniMaxH3-Easy/tree/main)
- [github ComfyUI-H3-Motion-Context](https://github.com/NikoDemon80/ComfyUI-H3-Motion-Context)

## RoLA ##

- [pablodawson/MiniMax-H3-360-Orbit-LoRA](https://huggingface.co/pablodawson/MiniMax-H3-360-Orbit-LoRA)
  - base model: MiniMax-H3 FL2VA pruned, int8 ConvRot (convrot8); Qwen3-VL-32B text encoder in nvfp4

## Article ##

[artkayv/minimax-uncensored](https://huggingface.co/artkayv/minimax-uncensored)
[【検閲で弾かれない！】無料でNano Banana級の編集力！？MiniMax H3を「非検閲・画像編集AI」として転用する最新ComfyUIワークフロー配布【SFW/NSFW対応・キャラ完全固定】](https://note.com/ai_hakase/n/n69eac85969fa)
[MiniMax-H3-Image のプロンプトエンハンサー用のモデルを検閲解除版に差し替えるために色々したメモ](https://note.com/nullpolab/n/nd2386b6823bb)

## 確認中 ##

MiniMax-H3 uncensored
[webmp3/Sakura-MiniMax-H3-Uncensored-GGUF](https://huggingface.co/webmp3/Sakura-MiniMax-H3-Uncensored-GGUF)

https://github.com/Carasibana/ComfyUI-H3-FaceRefine/
https://civitai.red/models/2877206/dasiwa-minimax-h3?modelVersionId=3391862
https://github.com/ukr8b3g-cmyk/H3-Character-Sheet-Designer
https://github.com/amao2001/ganloss-latent-space/tree/main/workflow/2026-11-09%20character%20designer

https://github.com/MieMieeeee/ComfyUI-Mie-Tela
https://github.com/Comfy-Org/ComfyUI/pull/17993
https://github.com/Comfy-Org/ComfyUI/pull/17989
https://github.com/1113800942/ComfyUI-H3MD-Character-Sheet-Designer
https://github.com/Mantux775/NVAI-open

[Python も ComfyUI も不要。C++20 + CUDA 単一バイナリ「tela」で MiniMax-H3 の音声付き動画をサクッ](https://zenn.dev/ainellc/articles/8403a4d74cdc65)
[github Tela](https://github.com/MieMieeeee/ComfyUI-Mie-Tela)
[我把 Tela 接进 ComfyUI 跑 MiniMax H3，速度更快，显存门槛大幅降低，6G 也可以试试](https://www.youtube.com/watch?v=C1kYB9bPqlE)

## 参考資料 ##

- [ポーズ集 データベース](https://ai-pose-gallery.pages.dev/)
- [MiniMax-H3 skills](https://github.com/MiniMax-AI/MiniMax-H3/tree/main/skills)
- [RelayVSR: ComfyUIでビデオを2倍・4倍にアップスケーリング](https://docs.comfy.org/ja/tutorials/utility/relayvsr)
- [tutorials minimax-h3](https://docs.comfy.org/ja/tutorials/video/minimax/minimax-h3)

## 目標 ##

### 1. テキストから画像生成 ###

### 2. 画像の解像度向上 ###

### 3. First-Last Frame 動画生成 ###

### 4. テキストから動画生成 ###

### 5. 画像編集 ###

### 6. 音声識別 ###

### 7. デスクトップ アシスタント アプリ ###

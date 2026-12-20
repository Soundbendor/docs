# Models available on the lab drive

Pretrained models the lab keeps in one shared, read-only collection, grouped by what they work on and what they do. This page lists what is held; it does not link to the files. Lab members: ask for additions with `sb-request model`. See [Requesting papers, datasets and models](https://github.com/Soundbendor/docs/wiki/Requesting-Papers-Datasets-and-Models).

*Gated* models need acceptance of the publisher's terms. They are kept for individual use under those terms and are not shared with the group.

58 models. Jump to: [Audio models](#audio-models) · [Text models](#text-models) · [Vision and multimodal models](#vision-and-multimodal-models).

## Audio models

29 models.

### Embeddings and feature extraction

| Model | Task | Version | Size (GB) | License | Gated | Source |
|---|---|---|---|---|---|---|
| [facebook/hubert-base-ls960](https://huggingface.co/facebook/hubert-base-ls960) | feature extraction (embeddings) | `dba3bb02fda4` | 0.76 | apache-2.0 | no | Hugging Face |
| [laion/clap-htsat-unfused](https://huggingface.co/laion/clap-htsat-unfused) | feature extraction (embeddings) | `8fa0f1c6d043` | 0.62 | apache-2.0 | no | Hugging Face |
| [laion/larger_clap_general](https://huggingface.co/laion/larger_clap_general) | feature extraction (embeddings) | `ada0c23a36c4` | 0.78 | apache-2.0 | no | Hugging Face |
| [laion/larger_clap_music](https://huggingface.co/laion/larger_clap_music) | feature extraction (embeddings) | `a0b4534a14f5` | 1.56 | apache-2.0 | no | Hugging Face |
| [laion/larger_clap_music_and_speech](https://huggingface.co/laion/larger_clap_music_and_speech) | feature extraction (embeddings) | `195c3a3e68fa` | 1.56 | apache-2.0 | no | Hugging Face |
| [microsoft/wavlm-base-plus](https://huggingface.co/microsoft/wavlm-base-plus) | feature extraction (embeddings) | `4c66d4806a42` | 0.76 | mit (model card) | no | Hugging Face |
| [worstchan/EAT-base_epoch30_finetune_AS2M](https://huggingface.co/worstchan/EAT-base_epoch30_finetune_AS2M) | feature extraction (embeddings) | `60d61e8b2e9e` | 0.36 | mit | no | Hugging Face |

### Classification and tagging

| Model | Task | Version | Size (GB) | License | Gated | Source |
|---|---|---|---|---|---|---|
| [laion/clap-htsat-fused](https://huggingface.co/laion/clap-htsat-fused) | audio classification | `365dea6ef167` | 0.62 | apache-2.0 | no | Hugging Face |
| [m-a-p/MERT-v1-330M](https://huggingface.co/m-a-p/MERT-v1-330M) | audio classification | `5240c2708a5a` | 5.25 | cc-by-nc-4.0 | no | Hugging Face |
| [m-a-p/MERT-v1-95M](https://huggingface.co/m-a-p/MERT-v1-95M) | audio classification | `12af15fef9d0` | 0.38 | cc-by-nc-4.0 | no | Hugging Face |
| [mispeech/dasheng-base](https://huggingface.co/mispeech/dasheng-base) | audio classification | `e0b0a2781868` | 0.34 | apache-2.0 | no | Hugging Face |
| [MIT/ast-finetuned-audioset-10-10-0.4593](https://huggingface.co/MIT/ast-finetuned-audioset-10-10-0.4593) | audio classification | `f826b80d2822` | 0.35 | bsd-3-clause | no | Hugging Face |
| [mtg-upf/discogs-maest-5s-pw-129e](https://huggingface.co/mtg-upf/discogs-maest-5s-pw-129e) | audio classification | `0d6285c11f21` | 0.34 | cc-by-nc-sa-4.0 | no | Hugging Face |
| [OpenMuQ/MuQ-large-msd-iter](https://huggingface.co/OpenMuQ/MuQ-large-msd-iter) | audio classification | `0562a57814f6` | 1.33 | cc-by-nc-4.0 | no | Hugging Face |
| [speechbrain/spkrec-ecapa-voxceleb](https://huggingface.co/speechbrain/spkrec-ecapa-voxceleb) | speaker verification | `0f99f2d0ebe8` | 0.09 | apache-2.0 | no | Hugging Face |

### Speech recognition and alignment

| Model | Task | Version | Size (GB) | License | Gated | Source |
|---|---|---|---|---|---|---|
| [anyspeech/zipa-large-crctc-ns-800k](https://huggingface.co/anyspeech/zipa-large-crctc-ns-800k) | phone recognition | `861eed23d6db` | 1.20 | cc-by-nc-sa-4.0 | no | Hugging Face |
| [facebook/wav2vec2-xlsr-53-espeak-cv-ft](https://huggingface.co/facebook/wav2vec2-xlsr-53-espeak-cv-ft) | speech recognition | `2c733782da56` | 1.26 | apache-2.0 | no | Hugging Face |
| [Montreal Forced Aligner models (en, es, fr, ja, zh, sv)](https://github.com/MontrealCorpusTools/mfa-models) | forced alignment |  | 1.36 | CC BY 4.0 | no | [MFA models](https://github.com/MontrealCorpusTools/mfa-models) |
| [openai/whisper-large-v3](https://huggingface.co/openai/whisper-large-v3) | speech recognition | `06f233fe06e7` | 3.09 | apache-2.0 | no | Hugging Face |
| [Systran/faster-whisper-large-v3](https://huggingface.co/Systran/faster-whisper-large-v3) | speech recognition | `edaa852ec7e1` | 3.09 | mit | no | Hugging Face |
| [torchaudio MMS_FA (wav2vec2 forced aligner)](https://pytorch.org/audio/stable/generated/torchaudio.pipelines.MMS_FA.html) | forced alignment |  | 1.26 | CC-BY-NC-4.0, MMS | no | [torchaudio](https://pytorch.org/audio/stable/generated/torchaudio.pipelines.MMS_FA.html) |

### Generation and synthesis

| Model | Task | Version | Size (GB) | License | Gated | Source |
|---|---|---|---|---|---|---|
| [charactr/vocos-mel-24khz](https://huggingface.co/charactr/vocos-mel-24khz) | vocoder | `0feb3fdd929b` | 0.05 | mit | no | Hugging Face |
| [CosyVoice 3 0.5B](https://huggingface.co/FunAudioLLM/Fun-CosyVoice3-0.5B-2512) | speech synthesis |  | 10.3 | apache-2.0 | no | [Hugging Face](https://huggingface.co/FunAudioLLM/Fun-CosyVoice3-0.5B-2512) |
| [Qwen/Qwen3-TTS-12Hz-1.7B-Base](https://huggingface.co/Qwen/Qwen3-TTS-12Hz-1.7B-Base) | text to speech | `fd4b25438912` | 4.54 | apache-2.0 | no | Hugging Face |
| [Qwen/Qwen3-TTS-Tokenizer-12Hz](https://huggingface.co/Qwen/Qwen3-TTS-Tokenizer-12Hz) | audio to audio | `7dd38ad4e9ba` | 0.68 | apache-2.0 | no | Hugging Face |
| [stabilityai/stable-audio-3-medium](https://huggingface.co/stabilityai/stable-audio-3-medium) | text to audio | `d4d3579395a8` | 10.44 | Stability AI Community | gated | Hugging Face |
| [stabilityai/stable-audio-3-small-sfx](https://huggingface.co/stabilityai/stable-audio-3-small-sfx) | text to audio | `05ca3857881c` | 3.49 | Stability AI Community | gated | Hugging Face |
| [SWivid/F5-TTS](https://huggingface.co/SWivid/F5-TTS) | text to speech | `84e5a410d9ce` | 1.35 | cc-by-nc-4.0 | no | Hugging Face |

### Source separation

| Model | Task | Version | Size (GB) | License | Gated | Source |
|---|---|---|---|---|---|---|
| [Demucs htdemucs](https://github.com/facebookresearch/demucs) | source separation |  | 0.08 | MIT | no | [Demucs on GitHub](https://github.com/facebookresearch/demucs) |

## Text models

17 models.

### Text generation (language models)

| Model | Task | Version | Size (GB) | License | Gated | Source |
|---|---|---|---|---|---|---|
| [allenai/Olmo-3.1-32B-Instruct](https://huggingface.co/allenai/Olmo-3.1-32B-Instruct) | text generation | `ac0587e4a774` | 64.5 | apache-2.0 | no | Hugging Face |
| [deepseek-ai/DeepSeek-V4-Flash](https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash) | text generation | `60d8d70770c6` | 159.63 | mit | no | Hugging Face |
| [distilgpt2](https://huggingface.co/distilgpt2) | text generation | `2290a62682d0` | 0.36 | apache-2.0 | no | Hugging Face |
| [ibm-granite/granite-4.0-h-small](https://huggingface.co/ibm-granite/granite-4.0-h-small) | text generation | `b8c0982bab7f` | 64.4 | apache-2.0 | no | Hugging Face |
| [meta-llama/Llama-3.3-70B-Instruct](https://huggingface.co/meta-llama/Llama-3.3-70B-Instruct) | text generation | `6f6073b42301` | 141.12 | Llama 3.3 Community | gated | Hugging Face |
| [microsoft/phi-4](https://huggingface.co/microsoft/phi-4) | text generation | `2db69c1c3e91` | 29.3 | mit | no | Hugging Face |
| [openai/gpt-oss-120b](https://huggingface.co/openai/gpt-oss-120b) | text generation | `b5c939de8f75` | 65.3 | apache-2.0 | no | Hugging Face |
| [Qwen/Qwen2.5-14B-Instruct](https://huggingface.co/Qwen/Qwen2.5-14B-Instruct) | text generation | `cf98f3b3bbb4` | 29.55 | apache-2.0 | no | Hugging Face |
| [Qwen/Qwen2.5-72B-Instruct-AWQ](https://huggingface.co/Qwen/Qwen2.5-72B-Instruct-AWQ) | text generation | `698703eae660` | 41.61 | qwen (Qwen license, research OK) | no | Hugging Face |
| [Qwen/Qwen2.5-7B-Instruct](https://huggingface.co/Qwen/Qwen2.5-7B-Instruct) | text generation | `a09a35458c70` | 15.24 | apache-2.0 | no | Hugging Face |

### Text understanding (fill mask, tagging, classification)

| Model | Task | Version | Size (GB) | License | Gated | Source |
|---|---|---|---|---|---|---|
| [bert-base-chinese](https://huggingface.co/bert-base-chinese) | fill mask | `8f23c25b06e1` | 0.41 | apache-2.0 | no | Hugging Face |
| [bert-base-uncased](https://huggingface.co/bert-base-uncased) | fill mask | `86b5e0934494` | 0.44 | apache-2.0 | no | Hugging Face |
| [distilbert-base-uncased](https://huggingface.co/distilbert-base-uncased) | fill mask | `12040accade4` | 0.27 | apache-2.0 | no | Hugging Face |
| [google/embeddinggemma-300m](https://huggingface.co/google/embeddinggemma-300m) | text embeddings | `57c266a740f5` | 1.27 | Gemma terms | gated | Hugging Face |
| [oliverguhr/fullstop-punctuation-multilang-large](https://huggingface.co/oliverguhr/fullstop-punctuation-multilang-large) | token classification | `345e80adc07e` | 2.26 | mit | no | Hugging Face |
| [sentence-transformers/all-mpnet-base-v2](https://huggingface.co/sentence-transformers/all-mpnet-base-v2) | text embeddings | `e8c3b32edf54` | 0.44 | apache-2.0 | no | Hugging Face |
| [typeform/distilbert-base-uncased-mnli](https://huggingface.co/typeform/distilbert-base-uncased-mnli) | zero shot classification | `cfa538a0fddb` | 0.27 | unstated (see card) | no | Hugging Face |

## Vision and multimodal models

11 models.

### Vision-language models

| Model | Task | Version | Size (GB) | License | Gated | Source |
|---|---|---|---|---|---|---|
| [CohereLabs/command-a-plus-05-2026-w4a4](https://huggingface.co/CohereLabs/command-a-plus-05-2026-w4a4) | vision-language | `ebd2d72c0f9a` | 131.9 | apache-2.0 | no | Hugging Face |
| [datalab-to/chandra-ocr-2](https://huggingface.co/datalab-to/chandra-ocr-2) | vision-language | `9f4aae71e1d6` | 10.61 | openrail (see LICENSE in repo) | no | Hugging Face |
| [deepseek-ai/DeepSeek-OCR-2](https://huggingface.co/deepseek-ai/DeepSeek-OCR-2) | vision-language | `aaa02f381194` | 6.79 | apache-2.0 | no | Hugging Face |
| [dots-studio/dots.ocr](https://huggingface.co/dots-studio/dots.ocr) | vision-language | `c0111ce6bc07` | 6.09 | mit | no | Hugging Face |
| [google/gemma-4-31b-it](https://huggingface.co/google/gemma-4-31b-it) | vision-language | `842da3794eaa` | 62.6 | apache-2.0 | no | Hugging Face |
| [meta-models/Muse-Glimmer-30B](https://huggingface.co/meta-models/Muse-Glimmer-30B) | vision-language | `1b461a261934` | 59.6 | apache-2.0 | no | Hugging Face |
| [MiniMaxAI/MiniMax-M3.1-Flash](https://huggingface.co/MiniMaxAI/MiniMax-M3.1-Flash) | vision-language | `ce7f4df87d2e` | 252.4 | minimax-community (read terms) | no | Hugging Face |
| [Qwen/Qwen2.5-VL-7B-Instruct](https://huggingface.co/Qwen/Qwen2.5-VL-7B-Instruct) | vision-language | `cc594898137f` | 16.60 | apache-2.0 | no | Hugging Face |
| [Qwen/Qwen3.5-27B](https://huggingface.co/Qwen/Qwen3.5-27B) | vision-language | `81a287ca484a` | 55.59 | apache-2.0 | no | Hugging Face |

### Image classification

| Model | Task | Version | Size (GB) | License | Gated | Source |
|---|---|---|---|---|---|---|
| [torchvision MobileNetV3-Small](https://pytorch.org/vision/stable/models/mobilenetv3.html) | image classification |  | 0.01 | BSD-3 | no | [torchvision](https://pytorch.org/vision/stable/models/mobilenetv3.html) |
| [torchvision ResNet-18 IMAGENET1K_V1](https://pytorch.org/vision/stable/models/resnet.html) | image classification |  | 0.05 | BSD-3 | no | [torchvision](https://pytorch.org/vision/stable/models/resnet.html) |

## Other models

| Model | Task | Version | Size (GB) | License | Gated | Source |
|---|---|---|---|---|---|---|
| homr optical music recognition (segmentation, transformer, staff and number models; ONNX) |  |  | 0.37 | CC BY-SA 4.0 | no | github.com/liebharc/homr release onnx_checkpoints, commit a398473a |

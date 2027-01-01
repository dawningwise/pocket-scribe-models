# Pocket Scribe models

Speech recognition and translation model packs for the 주머니 속기사 (Pocket Scribe) app. This repository holds no app code and no user data. The files are attached to [Releases](../../releases).

주머니 속기사 앱이 내려받는 음성 전사 모델과 번역 모델입니다. 앱의 **설정 → 전사 모델 관리**에서 **전사 모델 받기** 또는 **번역 모델 받기**로 설치합니다. 앱은 `catalog.json`의 Ed25519 서명과 파일별 SHA-256을 확인합니다.

| Release | Model | Source | License |
|---|---|---|---|
| `cohere-2-r1` | Cohere Transcribe 2.0 (2B), int8 ONNX | [CohereLabs/cohere-transcribe-2.0](https://huggingface.co/CohereLabs/cohere-transcribe-2.0), converted by [istupakov/cohere-transcribe-2.0-onnx](https://huggingface.co/istupakov/cohere-transcribe-2.0-onnx) | Apache-2.0 |
| `hy-mt3-r1` | Hy-MT3 1.8B, GGUF Q4_K_M (English → Korean translation) | [tencent/Hy-MT3-1.8B-GGUF](https://huggingface.co/tencent/Hy-MT3-1.8B-GGUF) | Apache-2.0 |

Each speech recognition pack also contains the [Silero VAD](https://github.com/snakers4/silero-vad) model (MIT). The license texts are inside each `pack.zip`.

Changes from the source: files are repackaged with a manifest. In speech recognition packs the token list is stored one token per line and a 128-band mel filterbank is added. In translation packs the prompts are added to the manifest. The model weights are unchanged.

`catalog` is the signed list the app reads. Do not edit it by hand.

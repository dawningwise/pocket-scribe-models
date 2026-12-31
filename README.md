# Pocket Scribe models

Speech recognition model packs for the 주머니 속기사 (Pocket Scribe) app. This repository holds no app code and no user data. The files are attached to [Releases](../../releases).

주머니 속기사 앱이 내려받는 음성 전사 모델입니다. 앱의 **설정 → 전사 모델 관리 → 전사 모델 받기**에서 설치합니다. 앱은 `catalog.json`의 Ed25519 서명과 파일별 SHA-256을 확인합니다.

| Release | Model | Source | License |
|---|---|---|---|
| `cohere-2-r1` | Cohere Transcribe 2.0 (2B), int8 ONNX | [CohereLabs/cohere-transcribe-2.0](https://huggingface.co/CohereLabs/cohere-transcribe-2.0), converted by [istupakov/cohere-transcribe-2.0-onnx](https://huggingface.co/istupakov/cohere-transcribe-2.0-onnx) | Apache-2.0 |

Each pack also contains the [Silero VAD](https://github.com/snakers4/silero-vad) model (MIT). The license texts are inside each `pack.zip`.

Changes from the source: files are repackaged with a manifest, the token list is stored one token per line, and a 128-band mel filterbank is added. The model weights are unchanged.

`catalog` is the signed list the app reads. Do not edit it by hand.

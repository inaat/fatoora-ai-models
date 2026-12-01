# Fatoora AI model files

Ready-to-use files of **Tencent WePocketModel 1.0 2B** for the Fatoora Now apps (shop PC and phone), so the apps
download them directly with no conversion step. Runs with llama.cpp (language model + mtmd vision projector).

## Files (release `wepm-2b-v1`)

| File | Size | What |
|---|---|---|
| `language-Q4_K_M.gguf` | 1.27 GB | language model, **unchanged** copy of Tencent's file |
| `wepm-vision-Q8_0.gguf` | 348 MB | vision encoder, **modified**: see below |
| `SHA256SUMS.txt` | | checksums |

## Source and changes

- Source: [tencent/WePocketModel1.0-2B-GGUF](https://huggingface.co/tencent/WePocketModel1.0-2B-GGUF), commit
  `dd02becf4693e72155bcf1a7274c3f08b3feedbe`.
- `language-Q4_K_M.gguf`: unchanged.
- `wepm-vision-Q8_0.gguf`: made from Tencent's `multimodal-BF16.gguf`. Its vision encoder weights (`model.visual.*`)
  were rearranged into llama.cpp's `qwen3vl_merger` projector layout (BF16 to F16 / F32, the patch embedding split
  into its two temporal halves), then the F16 weight matrices were quantized to Q8_0 with ggml. The position table
  stays F32. Tencent's MGVB layer and task heads are not included.
- Use with llama.cpp at commit `37b0f9c36ae910c5a445b3934e840084ebc9b132` (the commit WePocketModel pins).

## Pashto speech model (release `whisper-ps-v1`)

| File | Size | What |
|---|---|---|
| `ggml-pashto-medium-q5_0.bin` | 514 MB | Pashto speech to text for whisper.cpp, **modified**: see below |

- Source: [Nasimbahar/pashto-ghag-whisper-medium-asr](https://huggingface.co/Nasimbahar/pashto-ghag-whisper-medium-asr)
  ("Pashto Ghag", a fine-tune of openai/whisper-medium on 54 hours of Pashto speech), commit
  `ed20e00d47d0852ed24f07b4370c0bdac2e5f241`, license Apache 2.0 (model card).
- Changes: converted from `model.safetensors` to whisper.cpp's model format (weights renamed to whisper.cpp's
  names; mel filters and vocabulary from the stock multilingual Whisper model, which this fine-tune shares), then
  quantized to q5_0 with whisper.cpp. sha256 `3c72b6a2533ab78f61af9939e25031190a31549f08b44160a58070e66cc26282`.
- License: Apache License 2.0 ([LICENSE-Apache-2.0.txt](LICENSE-Apache-2.0.txt)); the weights belong to their author.

## License

Apache License 2.0, see [LICENSE](LICENSE) (Tencent's license file, unchanged). Copyright (C) 2026 Tencent.
The model weights are Tencent's; this repository only redistributes them in a ready-to-use form, with the changes
listed above.

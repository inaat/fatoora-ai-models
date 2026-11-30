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

## License

Apache License 2.0, see [LICENSE](LICENSE) (Tencent's license file, unchanged). Copyright (C) 2026 Tencent.
The model weights are Tencent's; this repository only redistributes them in a ready-to-use form, with the changes
listed above.

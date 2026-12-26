# Egor Pobozhii

Local-first AI.
Ternary LLMs, phone clusters, offline assistants.

I build models that run on hardware people already own, and label every number:
**measured**, **projected** or **hypothesis**.

## Now

- 27B ternary models on Snapdragon 8 Elite Gen 5 (SM8850, Adreno 840)
- Phone clusters with ggml-rpc (public v0.1.x is a remote-offload stand; authenticated TLS transport is a PC-tested prototype, not released)
- KrukoAI: local-first Android assistant (LLM, Whisper STT, Russian TTS, OCR/PDF)
- Ternary QAT for MoE

## Numbers

| Experiment | Result | Status |
|---|---|---|
| 36M Mixtral MoE, FP32 baseline | 16.20 PPL | measured (held-out TinyStories, 40×128) |
| 36M MoE, ternary PTQ | 3404.56 PPL — collapses | measured |
| 36M MoE, ternary QAT + outlier + calibration + mixed precision | 21.49 PPL vs matched FP32 control 19.56 PPL → real gap ~1.88 PPL | measured, 3-seed control; 36M testbed, not a shipping format |
| Ternary-Bonsai-2.5-27B, **nnopt OpenCL + MTP** (third-party Apache-2.0 runtime), Galaxy S26+ (SM8850, Adreno 840, 12 GB) | **14.9 tok/s** median (5×3×128), **14.39 tok/s** sustained 10 min, TTFT 3.0 s, weights 6.22 GB, peak ~6.46 GB, agreement 99.7% | measured on Galaxy S26+ ([nnopt-dev](https://huggingface.co/nnopt-dev/Ternary-Bonsai-2.5-27B-OpenCL)); not my runtime |
| Same 27B model, plain greedy (no MTP) | 7.16 tok/s decode, 17.7 tok/s prefill, TTFT 4.35 s, agreement 99.8% | measured on Galaxy S26+ |
| The same nnopt setup on my Redmi (SM8850) | 13.4–16.4 tok/s expected | **projected**, not run yet |
| Two-phone split: 2× SM8850, llama.cpp TQ2_0 + MTP + PE-LZT-S | 12.6–13.7 tok/s | **hypothesis**, not measured |
| Two-phone cable cluster: Redmi + ROG Phone 7, 37 MB/s, 70/30 TQ1_0 27B | ~2.8 tok/s (2.15 + 4.36 GiB), first runs | measured |
| PE-LZT wire size: fp32 logits → hidden state `h` (27B, vocab 248,320, hidden 5120) | 993,280 B → 5,120 B (8-bit `h`) / 10,240 B (fp16 `h`) per position; payload only | arithmetic; PC loopback on 0.6B: 31× single step, 35× at R=4 verify (measured on PC, not on phones) |
| Qwen3.5-35B-A3B Q3 mixed, 5.77 GB, fits in RAM | 6.3 tok/s decode | measured on phone |
| Qwen3.5-35B-A3B IQ2_XXS, 11 GB via mmap | 0.1 tok/s generation, SwapPss 4.33 GB | measured — unusable |

## Projects

| Project | What | Status |
|---|---|---|
| [stories15m-moe-qat](https://github.com/ggarembroo/stories15m-moe-qat) | Ternary QAT testbed for a 36M Mixtral MoE | MIT; reproducible testbed |
| [peht-architecture-whitepaper](https://github.com/ggarembroo/peht-architecture-whitepaper) | Defensive publication: PE-LZT, D*, PE-VCA + 11 more vectors | DOI + OpenTimestamps; [ERRATA](https://github.com/ggarembroo/peht-architecture-whitepaper/blob/master/ERRATA.md) and [LIMITS](https://github.com/ggarembroo/peht-architecture-whitepaper/blob/master/LIMITS.md) added |
| [phone-cluster](https://github.com/ggarembroo/phone-cluster) | Two Android phones, one ggml-rpc LLM | v0.1.1: remote-offload stand, not true layer split; TLS/HMAC/Keystore prototype tested on PC only, unreleased |
| [autosplit-sweep](https://github.com/ggarembroo/autosplit-sweep) | Speed-aware tensor split sweep on heterogeneous ggml-rpc nodes | scripts + CSV results |
| [krukoai-releases](https://github.com/ggarembroo/krukoai-releases) | KrukoAI: local-first Android assistant (LLM, Whisper STT, Russian TTS, OCR/PDF) | closed-source APK releases 1.0.0–1.2.0 |
| [dspark-logsnr-checkpoint](https://github.com/ggarembroo/dspark-logsnr-checkpoint) | Synthetic PyTorch checkpoint for llama.cpp PR #30657 verification | PR open/draft |
| [kruko-whisper-rn](https://github.com/ggarembroo/kruko-whisper-rn) | Whisper.rn fork for Kruko: JS/TS input contract hardening | v1.0.0, based on upstream 0.7.4; native code untouched |

### Upstream work in forks

- [llama.cpp](https://github.com/ggarembroo/llama.cpp): ggml-rpc / OpenCL fixes, DSpark log-SNR, TQ2_0 SMMLA/i8mm. Upstream PRs #30415 and #31512 merged; #30657 open/draft; #33264 (nbytes overflow) open.
- [whisper.rn](https://github.com/ggarembroo/whisper.rn): input normalization branch `feat/pcm-input-hardening`.

## Stack

PyTorch, transformers, llama.cpp / ggml (CPU, OpenCL, Vulkan), Android NDK, React Native, ONNX Runtime, CUDA

## Contact

GitHub [@ggarembroo](https://github.com/ggarembroo)

---

Text and tables © 2026 Egor Pobozhii, licensed under [CC BY 4.0](LICENSE) (SPDX: `CC-BY-4.0`). Code in linked repositories is under their own licenses.

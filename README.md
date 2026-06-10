# ASR model mirror (plain-file, raw-fetchable)

Chunked mirror of speech-recognition models for environments whose network
allowlist covers `raw.githubusercontent.com` but not HuggingFace / GitHub
Release assets (e.g. the claude.ai code-execution sandbox).

## sense-voice/

[SenseVoice-Small](https://github.com/FunAudioLLM/SenseVoice) (zh / en / ja /
ko / yue, punctuation + ITN built in), int8 ONNX export by
[k2-fsa/sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx)
(`sherpa-onnx-sense-voice-zh-en-ja-ko-yue-int8-2024-07-17`).

`model.int8.onnx` (239,233,841 bytes) exceeds GitHub's 100 MB per-file limit,
so it is split into `model.int8.onnx.partNN`. Reassemble:

```bash
cat model.int8.onnx.part* > model.int8.onnx        # order per parts.txt
sha256sum -c SHA256SUMS                            # last line checks the result
```

Licensing: model weights by Alibaba FunAudioLLM — see the
[FunASR model license](https://github.com/modelscope/FunASR?tab=readme-ov-file#license);
this repo only re-hosts the unmodified sherpa-onnx export, split into chunks.

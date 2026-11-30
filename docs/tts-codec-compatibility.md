# TTS codec compatibility record

This record captures the measured compatibility boundary for Spark-TTS against
Soup `0.78.0`. It does not change dependency pins or claim that Soup can train
with Spark's raw-audio path.

## Spark-TTS

### Resolver

- Resolver host: Windows; `uv 0.13.8`.
- Target: Linux x86_64, CPython 3.12.
- Spark source: `SparkAudio/Spark-TTS` commit
  [`2f1ea9082400547242641f5271b6f941c9f439d1`](https://github.com/SparkAudio/Spark-TTS/commit/2f1ea9082400547242641f5271b6f941c9f439d1).
- The upstream requirements pin `transformers==4.46.2`; Soup's `train` extra
  requires `transformers>=5.16.1`.

The resolver input combines the upstream `requirements.txt` at the commit above
with `soup-cli[train,audio]==0.78.0` on a separate line. The exact command was:

```text
uv pip compile --python-version 3.12 --python-platform x86_64-unknown-linux-gnu --no-annotate --no-header spark-soup.in
```

Result:

```text
error: No solution found when resolving dependencies
  cause: Because soup-cli[train]==0.78.0 depends on transformers>=5.16.1 and you require transformers==4.46.2, we can conclude that your requirements and soup-cli[train]==0.78.0 are incompatible.
         And because you require soup-cli[train]==0.78.0, we can conclude that your requirements are unsatisfiable.
```

`transformers==4.46.2` and Soup's `transformers>=5.16.1` cannot be installed
together. The upstream repository ships `sparktts` source but no installable
`sparktts` PyPI distribution.

### Isolated encoder smoke

- Google Colab, Linux 6.6.159+ / glibc 2.39, CPython 3.12.16.
- Tesla T4; driver 580.82.07; CUDA 13.0 runtime.
- Torch `2.5.1+cu121`, torchaudio `2.5.1+cu121`, Transformers `4.46.2`.
- Official model: `SparkAudio/Spark-TTS-0.5B`; same source commit as above.
- Input: upstream `example/prompt_audio.wav`.
- `BiCodecTokenizer.tokenize()` returned global codes with shape `[1, 1, 32]`
  and semantic codes with shape `[1, 497]`. One call took 0.73 seconds after
  model initialization.

The local Torch and torchaudio wheel build suffixes were selected as `+cu121`
for the Colab GPU; their pinned base versions remained `2.5.1`. The run logged
missing-buffer warnings for `mel_transformer.spectrogram.window` and
`mel_transformer.mel_scale.fb`, but returned both code tensors.

### Limits

This is a resolver check plus one isolated encoder smoke, not a combined Soup
installation, Soup training run, quality measurement or throughput benchmark.
It establishes that the upstream Spark stack as pinned cannot coexist with
Soup's current Transformers floor. No dependency bounds or public config were
changed. Keep Spark raw-audio training refused; pre-encode in Spark's own
environment and use the existing `chatml` path until upstream compatibility is
verified.

---
layout: post
title:  "Fast Demucs: an hour of music separated in 6.4 seconds"
date:   2026-12-03 16:30:00 +0000
categories: software audio
---
{% include analytics.html %}

[Demucs](https://github.com/adefossez/demucs) splits a recording into vocals, drums, bass and everything else. Its Hybrid Transformer model, `htdemucs` ([paper](https://arxiv.org/abs/2211.08553)), is one of the best open models for the job, and many tools run it to take the vocals out of music or the music out of speech. On an RTX 3090 it separates an hour of audio in 69 seconds.

I asked whether it could run 100 times faster on the same card by using the GPU properly, without retraining or changing the model.

- **100 times faster is impossible,** and simple arithmetic shows why.
- **It does run 10.8 times faster.** The output differs from the standard output by far less than two standard runs differ from each other.

The code is in my fork, [mrmartin/demucs](https://github.com/mrmartin/demucs). I have also opened a [pull request to the official repository](https://github.com/adefossez/demucs/pull/15).

## Why not 100 times

htdemucs cuts audio into 7.8-second segments that overlap by a quarter, so an hour of audio is 616 segments.

- **Each segment costs 335 billion floating-point operations,** 63% of them in the transformer.
- **An hour of audio therefore costs 206 trillion operations.**
- **The standard path takes 69 seconds for that,** an average of 3 TFLOPS: 12% of what the card can do in FP32.
- **100 times faster means under 0.7 seconds,** which needs about 300 TFLOPS sustained.

The RTX 3090 cannot do that in any arithmetic. These are the peaks I measured at its 350 W power limit, and the time an hour of audio would take if every operation ran at that peak:

| Arithmetic | Measured peak | Fastest possible hour |
|---|---:|---:|
| FP32 | 24.7 TFLOPS | 8.4 s |
| FP16 tensor cores, FP32 accumulation | 71 TFLOPS | 2.9 s |
| FP16 tensor cores, FP16 accumulation | 119 TFLOPS | 1.7 s |
| INT8 tensor cores | 232 TOPS | 0.9 s |

Even the INT8 peak, which would change the output, does not reach 100 times. The only way there is a smaller model, for example by distilling htdemucs into a student network. I estimated that at 25 to 30 times faster, for about two GPU-days of training, and did not try it. The goal here was the same model and the same output.

## Where the time went

Profiling the standard path, `apply_model`, showed two problems.

- **One segment at a time does not fill the GPU.** A forward pass is hundreds of kernels, each on a small tensor, and the GPU waits for Python to launch the next one.
- **One GroupNorm kernel takes 47% of the GPU time.**
  - htdemucs normalises with `GroupNorm(1, C)` in every residual branch and after every transformer layer.
  - With a single group, PyTorch computes each sample's statistics in a single thread block. That keeps one of the card's 82 streaming multiprocessors busy while the other 81 wait.
  - On a minute of music, that one kernel takes 505 of 1,075 ms of GPU time.

## What the fast path does

1. **Batching.** It runs all segments of a track through the model 16 at a time, and overlap-adds the results as they come back.
2. **CUDA graphs.** It replays the whole forward pass as a CUDA graph: one launch per batch instead of hundreds.
3. **Faster GroupNorm.** It computes the GroupNorm statistics with many blocks per sample, or folds them into the neighbouring kernels.
4. **FP16 where it is safe.** Weights and activations are stored in FP16 and multiplied on the tensor cores. Every normalisation statistic, the softmax, the FFTs and the overlap-add stay in FP32.
5. **Fused Triton kernels.** Most of the model runs as [Triton](https://github.com/triton-lang/triton) kernels:
   - **The residual branch:** each branch (convolution, GroupNorm, GELU, 1×1 convolution, GroupNorm, GLU, scale, residual add) runs in five launches. Its hidden tensor, twice as wide as the input, is never written to memory. The second GroupNorm's statistics come from a small matrix of the hidden layer's products instead of a second pass.
   - **Convolutions** run as implicit matrix products, with their activations fused in.
   - **The stride-4 transposed convolutions** run as four interleaved dense products, with no zeros inserted.
   - **Attention** runs as flash attention.
   - **The STFT framing and the inverse-STFT overlap-add** each run as a single kernel.

How much each step bought, measured while developing it on Demucs 4.0.1 (seconds per hour of audio):

| Step | Seconds | Speed-up |
|---|---:|---:|
| Standard `apply_model` | 61.2 | 1× |
| Batching, CUDA graph, GroupNorm and residual-branch kernels, FP32 | 21.0 | 2.9× |
| The same in FP16 | 13.2 | 4.6× |
| All Triton kernels and fusions, FP16 | 4.98 | 12.3× |
| Plus INT8 transformer, less segment overlap, two stems only | 4.11 | 14.9× |

The last row is not in the release, because it changes the output by more than the model's own run-to-run noise.

## Results

I re-measured on Demucs 4.1 with input and output in host memory, as the command line keeps them. The setup was an RTX 3090 at 350 W, PyTorch 2.8 and Triton 3.4. That adds data transfers, so the numbers are a little slower than the development numbers above.

| Model, seconds per hour of audio | Standard | `--fast` | Speed-up | `--fast-precision fp32` |
|---|---:|---:|---:|---:|
| htdemucs | 69.1 | 6.40 | **10.8×** | 22.7 (3.0×) |
| htdemucs_ft (a bag of 4 models) | 274.2 | 23.8 | **11.5×** | 94.0 (2.9×) |
| htdemucs_6s (6 sources) | 68.8 | 7.56 | **9.1×** | 23.3 (3.0×) |

## Is it the same output?

Demucs itself is not deterministic: each run shifts the audio by a random fraction of a second before separating it. So the bar is the difference between two standard runs.

I measured agreement as signal-to-distortion ratio (SDR) on the vocals of the 144 [MUSDB18](https://sigsep.github.io/datasets/musdb.html) preview clips. Higher means closer, and every 10 dB is ten times less error energy.

| Compared with a standard run | Median agreement |
|---|---:|
| Another standard run, different random shift | 24.3 dB |
| `--fast` (FP16), same shift | 57.6 dB |
| `--fast-precision fp32`, same shift | 75.2 dB |

- **On every clip, the FP16 path is closer to the standard output than a second standard run is.**
- **Against the true vocals, the quality is identical:** 8.369 dB mean SDR on the MUSDB test clips, with and without `--fast`.

## Using it

```bash
pip install "git+https://github.com/mrmartin/demucs@fast-inference"
demucs --fast song.mp3                          # FP16, the default
demucs --fast --fast-precision fp32 song.mp3    # the model's own arithmetic, 3x faster
demucs --fast --fast-max-vram 4 song.mp3        # use at most 4 GiB of GPU memory
```

From Python, use `demucs.api.Separator(fast=True)` or `demucs.fast.apply_model_fast`, which takes the same arguments as `apply_model`.

- **Requirements:** an NVIDIA GPU of compute capability 7.5 or newer, and Triton, which comes with PyTorch on Linux. It has only been tested on the RTX 3090.
- **The first run compiles and tunes the kernels.** That takes about six and a half minutes; after that they load from a cache.
- **Anything unsupported falls back.** Without a CUDA GPU or Triton, or with another model, it prints a warning and separates the standard way.
- **The gain is on long files.** A single short file is not faster, because start-up dominates. A 16-minute file takes 13.6 s instead of 28.9 s from start to finish, and several files in one call share the compiled kernels.

## How it was made

I directed Claude Code agents (Opus 5.5) through the work.

- **The first agent** measured the card and analysed and profiled the model. It then wrote the kernels one step at a time and checked each step against the noise floor above.
- **The second agent** ported the result to the current Demucs as an opt-in `--fast` flag, with tests and documentation.

The full method and every measurement are in [docs/fast.md](https://github.com/mrmartin/demucs/blob/fast-inference/docs/fast.md).

The original Facebook Research repository is archived. Its author now maintains Demucs at [adefossez/demucs](https://github.com/adefossez/demucs), whose README says no new features for now. The pull request may therefore stay open for a while; the fork is there either way.

# Running LLMs on alioth (Qwen3.5-4B notes)

Field notes from getting a local LLM running on the phone (Redmi K40 / alioth,
SD870, Adreno 650, 5.4 GB RAM), llama.cpp master as of 2026-12-13. The phone
runs in charger mode (`tablet-charger-hold`, screen dark, no gamescope) which
frees RAM for inference; a sustained GPU load test (126k compute submits over
75 s) showed charger mode does not affect GPU stability.

## TL;DR — the fast configuration

    taskset -c 4-7 llama-cli -m Qwen3.5-4B-Q4_K_M.gguf -t 4 -c 2048

* **~6.7 t/s generation, ~16-19 t/s prompt processing** on CPU.
* Build with `-DGGML_NATIVE=OFF -DCMAKE_C_FLAGS="-march=armv8.2-a+dotprod+fp16+lse"`
  (and the same for CXX). **gcc's `-march=native` misses dotprod on this
  ported kernel** even though all 8 cores expose `asimddp`; the dotprod quants
  kernels are worth ~+37% prompt processing. Verified:
  `echo | gcc -march=native -dM -E - | grep DOTPROD` is empty, the explicit
  `-march` defines it.
* **Use `-t 4`, not more.** The SoC is heterogeneous (4 big + 4 little);
  `-t 6` oversubscribes the little cores and measured ~35% *slower*
  (4.5 vs 6.7 t/s generation). `taskset -c 4-7` pins to the big cluster and
  helps prompt processing further.
* ik_llama.cpp was tested and gives **no advantage** for this model on this
  CPU once threads are set correctly (6.7 t/s either way; its default thread
  handling is much worse: 2.1 t/s at `-t 6`). Its IQK path also requires
  `__ARM_FEATURE_DOTPROD` to be defined at all — with broken native detection
  it silently falls back to stubs that don't even compile (upstream issue
  #2651).

## Vulkan: works, but slower than CPU

The image's Turnip (Mesa 26.3, `deckard-mesa-linux-aarch64`) **GPU-faults**
(`gpu fault ring 0 ... status 00E41005`, hangcheck recover) on llama.cpp's
compute shaders — every model, quant and flag combination tested. This matches
upstream llama.cpp issue [#33929](https://github.com/ggml-org/llama.cpp/issues/33929)
(same Adreno 650): shaders compiling to more than ~32 registers/thread hang
the a650, and the fix shipped in newer Mesa.

Workaround that works (no pacman, userspace only): build Mesa main's Turnip
(`-Dvulkan-drivers=freedreno`, meson >= 1.7 via a venv) and point the loader
at it:

    export VK_ICD_FILENAMES=~/IA/deps3/share/vulkan/icd.d/freedreno_icd.aarch64.json

With Mesa 27.0-dev the backend runs, but:

* **Q4_K_M produces garbage** (the 8-bit pack/unpack miscompile, upstream
  issue #30821); **Q4_0 is correct**.
* Speed is **0.7 t/s** — ~7x slower than the CPU path. Upstream's Vulkan
  matvec path is known-weak on Adreno 6xx; the 20+ t/s patch stack exists only
  as an un-upstreamed proposal (#33929).

Conclusion: CPU is the way to run models on this hardware today; Vulkan is
kept for experiments (`~/IA/run-qwen-vulkan.sh` on the test device).

## Helper scripts (on the test device, ~/IA/)

| script | what |
|---|---|
| `run-qwen-cpu.sh` | interactive CLI, best config above |
| `serve-qwen.sh` | OpenAI-compatible server on :8011 (8081 is taken by socat) |
| `run-qwen-vulkan.sh` | Vulkan path, Q4_0, needs the custom ICD |
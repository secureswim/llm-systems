# LLM Systems: Efficient Inference & Post-Training

Four projects on making LLM inference faster and leaner on CPUs and GPUs, and on post-training small models with verifiable rewards. Each project lives in its own repository.

| Project | What it does | Repository |
| --- | --- | --- |
| Structure-Aware Attention | Syntax-aware attention in a C++ llama.cpp driver: Tree-sitter ASTs drive sequence-ID masking and KV-cache subtree eviction, cutting live KV state by 45–58% with 40/40 outputs token-identical. | [efficient-attention](https://github.com/secureswim/efficient-attention) |
| Mamba-3 Kernels | Mamba-3 SISO and rank-4 MIMO decode kernels in C++ with AVX2/FMA SIMD in a ggml graph, validated against PyTorch over 1,000 steps. | [mamba3-cpu](https://github.com/secureswim/mamba3-cpu) |
| Gated DeltaNet Benchmark | CPU benchmark with FP64 validation and STREAM/roofline models, reaching 3.52× prefill scaling to 17.6K tok/s on 6 cores. | [cpu-inference-gdn](https://github.com/secureswim/cpu-inference-gdn) |
| Off-Policy RL Post-Training | Text-to-SQL post-training on Llama-3.2-1B: batched llama.cpp sampling (2.65× rollouts/hour) and an execution-based SQL verifier feeding DPO, KTO and importance-weighted policy gradient on NF4 QLoRA; KTO raised held-out pass@1 from 13.1% to 35.0%. | [super-succotash](https://github.com/secureswim/super-succotash) |

**Stack:** C++, llama.cpp, ggml, PyTorch, QLoRA, SLURM

## Clone all four projects

Each submodule points to a specific commit. The links above open the individual repositories, where you'll find setup instructions and results.

```bash
git clone --recurse-submodules https://github.com/secureswim/llm-systems.git
cd llm-systems
git submodule status
```

For an existing clone, run `git submodule update --init --recursive`. The `text-to-sql-post-training` directory tracks the `super-succotash` repository.

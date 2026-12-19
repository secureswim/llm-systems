# LLM Systems: Efficient Inference & Post-Training

Four projects on LLM systems and reinforcement learning (RL) post-training. Each project is a Git submodule pinned to a specific commit. Follow a project link to explore that version’s source code, experiments, and setup instructions.

| Project | Implementation and results |
| --- | --- |
| [Structure-Aware Attention](https://github.com/secureswim/efficient-attention/tree/236d1fa0b930fd725aa05f84656de9aba1bd5c08) | Used sequence IDs in llama.cpp to isolate Python functions and Markdown sections. Evicting an unrelated subtree reduced its live KV state by 45–58%. All 40 output comparisons matched token for token. |
| [Mamba-3 CPU Kernels](https://github.com/secureswim/mamba3-cpu/tree/1d2505929146fd96b882d3f974a7a561451908c0) | Implemented SISO and rank-4 MIMO decode kernels in C++ with AVX2 and FMA. Checked the ggml implementation against PyTorch over 1,000 steps. |
| [Gated DeltaNet Benchmark](https://github.com/secureswim/cpu-inference-gdn/tree/eb1a7c83a8e7b0778a548a225ff0e734a33b1e34) | Benchmarked the CPU operator against an FP64 reference. At a 4,096-token prompt length, six workers reached 17.6K operator tokens/s during prefill, a 3.52× speedup over one worker. |
| [Text-to-SQL Post-Training](https://github.com/secureswim/super-succotash/tree/371b5f7f822fb8f2d2f6ba338a328afe6b288c43) | Combined batched llama.cpp sampling with SQL execution feedback and QLoRA training on A100 GPUs. KTO raised held-out pass@1 from 13.1% to 35.0% on Llama 3.2 1B Instruct. |

## Clone all four projects

```bash
git clone --recurse-submodules https://github.com/secureswim/llm-systems.git
cd llm-systems
git submodule status
```

If you already cloned this repository, run `git submodule update --init --recursive` from its root after pulling changes.

The `text-to-sql-post-training` directory points to [super-succotash](https://github.com/secureswim/super-succotash). The other directories use their original repository names. Model weights and datasets are separate downloads where required.

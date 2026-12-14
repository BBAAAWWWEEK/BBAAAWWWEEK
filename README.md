# Jooho Lee

**ML Systems Engineer · LLM inference**

I work on GPU kernels and serving reliability in vLLM. I also build retrieval systems for offline environments and evaluate models that predict gene expression from tissue images.

## Merged contributions

**Gemma3n sparse GELU** · [vLLM #48498](https://github.com/vllm-project/vllm/commit/78e84261ab2ffb691a8079d698d1f3f96ecb7635)

I helped fuse per-row thresholding, GELU and gated multiplication into one Triton kernel. Rounding near the threshold can change which outputs are zero, so the tests check both numerical error and the pattern of zeros. The A100 benchmark reported a **2.59× geometric mean kernel speedup** over the `torch.compile` baseline across 42 input shapes.

**Graph memory** · [vLLM #41714](https://github.com/vllm-project/vllm/commit/a045c7425f39997f4a319d9e671c9d00590e321a), [#58243](https://github.com/vllm-project/vllm/commit/7128f568ac036f7b7f21860d1928747ac6f78213)

A multimodal model can capture its encoder in a CUDA Graph even when decoder graphs are disabled. I added a separate estimate for encoder memory and helped fix an early return in Model Runner V2 that skipped it.

**MXFP4 inference** · [vLLM #48417](https://github.com/vllm-project/vllm/commit/ce2aecc4dc42151d63f65d51c675edf28d40d671)

I routed activation quantization in the MXFP4 linear layer through FlashInfer’s CuTe-DSL backend and updated the PyTorch custom operator so tracing uses the same signature.

**Streaming transcription** · [vLLM #42478](https://github.com/vllm-project/vllm/commit/a07765c6bd102bc1beaa5226d0fe5291b30a8524)

Qwen3-ASR could send a language tag in pieces and leak part of it into a transcript. I added a parser that buffers incomplete prefixes while letting plain text through immediately.

**Embedding usage** · [LiteLLM #29660](https://github.com/BerriAI/litellm/commit/cb041966bf3502c56221ea2605e0b0373dce4cac)

I fixed token counting for Hugging Face embedding requests so literal strings such as `<|fim_prefix|>` no longer trigger a tokenizer error.

> I submitted these PRs as `BWAAEEEK`. That account is currently suspended, so some PR pages may be unavailable. The links point to merged upstream commits, including LiteLLM’s integration commit.

## Selected projects

**Repository analysis.** I built a workflow that maps a codebase, generates documentation and retrieves relevant source files to answer questions about the repository. It runs in environments without external model APIs.

**Document retrieval.** I built an on-premises search service from ingestion through reranking. I paired vLLM with Qdrant and added job retries and query traces so operators could recover failed indexing jobs and inspect the passages behind an answer.

## Research and publications

**Computational pathology · Ongoing**  
I compare models that predict spatial gene expression from histology slides. Before scoring predictions, I check for tissue overlap across data splits and align the spot and gene identifiers in each output.

**Published · IEEE Access, 2023**  
[Companion Animal Disease Diagnostics Based on Literal-Aware Medical Knowledge Graph Representation Learning](https://doi.org/10.1109/ACCESS.2023.3324046) · Co-author · [Open manuscript](https://arxiv.org/abs/2309.03219)

**Preprint · 2023**  
[Connector 0.5: A unified framework for graph representation learning](https://arxiv.org/abs/2304.13195) · Co-author

**Granted patent · 2023**  
Co-inventor of a context-aware recommendation system for retail kiosks. [Korean Patent 10-2511634](https://doi.org/10.8080/1020220087796)

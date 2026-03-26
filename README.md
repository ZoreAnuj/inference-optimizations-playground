# LLM Inference Optimizations Playground

This repository implements and benchmarks increasingly complex optimizations for large language model inference. It serves as a hands-on exploration of techniques to improve the speed and efficiency of LLM serving, a core challenge in production AI systems.

## Key Features
*   Implements foundational optimizations like KV caching and speculative decoding.
*   Benchmarks performance improvements (latency, throughput) for each technique.
*   Provides clear, documented code to explain the mechanics of each optimization.
*   Modular structure to easily test and combine different approaches.

## Tech Stack
*   Python
*   PyTorch
*   Hugging Face Transformers
*   Custom CUDA kernels (for select optimizations)

## Getting Started
```bash
git clone https://github.com/zoreanuj/inference-optimizations-playground.git
cd inference-optimizations-playground
pip install -r requirements.txt
python run_benchmark.py --model <model_name> --optimization kv_cache
```
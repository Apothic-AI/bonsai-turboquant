# Bonsai TurboQuant Wrapper

This repository provides the Bonsai launch scripts and model helpers. The actual TurboQuant runtime lives in the forked `llama.cpp` checkout:

- `llama.cpp` fork: [Apothic-AI/llama.cpp-1bit-turboquant](https://github.com/Apothic-AI/llama.cpp-1bit-turboquant.git)
- Wrapper repo: this repository

TurboQuant does not change Bonsai's 1-bit weights. It changes the KV cache format so the model uses much less VRAM at runtime.

## Quick Start

Clone the wrapper repo and the TurboQuant `llama.cpp` fork side by side:

```sh
git clone https://github.com/Apothic-AI/bonsai-turboquant.git
git clone https://github.com/Apothic-AI/llama.cpp-1bit-turboquant.git ../prism-llama.cpp
cd bonsai-turboquant
```

Build the forked `llama.cpp` checkout with CUDA:

```sh
cd ../prism-llama.cpp
cmake -S . -B build-tbq-cuda -DGGML_CUDA=ON -DLLAMA_BUILD_SERVER=ON -DLLAMA_BUILD_TOOLS=ON
cmake --build build-tbq-cuda -j
cd ../bonsai-turboquant
```

Download Bonsai model weights and Python tooling if needed:

```sh
./setup.sh
```

Run Bonsai through the TurboQuant-enabled server:

```sh
BONSAI_LLAMA_BIN_DIR=../prism-llama.cpp/build-tbq-cuda/bin \
BONSAI_CACHE_TYPE_K=tbq4_0 \
BONSAI_CACHE_TYPE_V=tbq3_0 \
./scripts/start_llama_server.sh
```

The same override works for direct prompts:

```sh
BONSAI_LLAMA_BIN_DIR=../prism-llama.cpp/build-tbq-cuda/bin \
BONSAI_CACHE_TYPE_K=tbq4_0 \
BONSAI_CACHE_TYPE_V=tbq3_0 \
./scripts/run_llama.sh -p "Who are you?"
```

## Model Selection

`BONSAI_MODEL` chooses the model size. Valid values are `8B` (default), `4B`, and `1.7B`.

```sh
BONSAI_MODEL=4B ./scripts/start_llama_server.sh
```

## Notes

- The wrapper scripts default to `f16/f16` cache types unless you set `BONSAI_CACHE_TYPE_K` and `BONSAI_CACHE_TYPE_V`.
- If you clone the fork somewhere else, set `BONSAI_LLAMA_BIN_DIR` to the directory containing `llama-server` and `llama-cli`.
- The server listens on `http://localhost:8080` by default.

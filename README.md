# Awesome-Machine-Learning-Acceleration-On-Apple-Silicon

# Awesome-Machine-Learning-Acceleration-On-Apple-Silicon

Top Machine Learning Acceleration On Apple Silicon (Opensource) 🌟 Star if you like it! 🌟

A curated list of top machine learning acceleration frameworks, Apple Silicon (M1/M2/M3/M4/M5) MLX & Metal GPU libraries, Neural Engine (ANE) compilers, local LLM inference runtimes, and distributed Mac clusters—featuring commercial SaaS/Hosted platforms alongside their open-source equivalents.

---

## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source Equivalents & Tools](#open-source-equivalents--tools)
  - [Core Apple Silicon ML Frameworks & Metal/ANE Accelerators](#core-apple-silicon-ml-frameworks--metalane-accelerators)
  - [High-Speed Apple Silicon LLM Inference Engines](#high-speed-apple-silicon-llm-inference-engines)
  - [Cross-Platform Local Model Runners & Desktop AI Studios](#cross-platform-local-model-runners--desktop-ai-studios)
  - [Distributed Mac Clustering & Multi-Device Inference](#distributed-mac-clustering--multi-device-inference)
  - [Apple Silicon Fine-Tuning, Vision, Audio & Image Diffusion](#apple-silicon-fine-tuning-vision-audio--image-diffusion)
- [Contributing](#contributing)

---

## SaaS/Hosted Platforms

Commercial, cloud-hosted inference platforms, proprietary desktop wrappers, and managed Apple Silicon cloud infrastructure.

* **[LM Studio](https://lmstudio.ai)** - Popular proprietary desktop studio for discovering, downloading, and running quantized GGUF and Apple Silicon MLX models locally with an OpenAI-compatible API.
* **[Apple Private Cloud Compute (Apple Silicon Cloud)](https://apple.com)** - Apple's proprietary stateless cloud AI infrastructure built on custom Apple Silicon servers for large foundation model inference.
* **[Ollama Cloud & Enterprise](https://ollama.com)** - Commercial hosted endpoints, model registry sync, and enterprise support complementing the open-source Ollama runtime.
* **[vLLM Cloud / Red Hat AI Inference Server](https://redhat.com)** - Enterprise-supported cloud and hybrid deployments of vLLM with production SLAs and distributed scaling.
* **[MacStadium / Scaleway Apple Silicon Cloud](https://macstadium.com)** - Managed bare-metal M-series Mac mini and Mac Studio cloud servers for remote MLX/Metal training, inference, and CI/CD.
* **[Msty (Commercial Studio Features)](https://msty.app)** - Proprietary desktop AI workspace combining local Ollama/MLX execution with cloud model routing and knowledge stacks.
* **[Backyard AI](https://backyard.ai)** - Commercial desktop and cloud-tethered local LLM application optimized for Apple Silicon with mobile device tethering.

---

## Open-Source Equivalents & Tools

Free and open-source software (FOSS) Apple Silicon array frameworks, Metal/ANE kernels, MLX inference servers, GGUF/llama.cpp runners, and Mac cluster tools.

### Core Apple Silicon ML Frameworks & Metal/ANE Accelerators

* **[Apple MLX](https://github.com)** - Apple's official open-source NumPy/PyTorch-like array framework designed specifically for unified memory and Metal GPU acceleration on Apple Silicon.
* **[MLX Swift](https://github.com-swift)** - Official open-source Swift API for MLX enabling native hardware-accelerated machine learning on macOS, iOS, and iPadOS.
* **[PyTorch MPS (Metal Performance Shaders Backend)](https://github.com)** - Native open-source PyTorch backend leveraging Apple's Metal Performance Shaders for GPU-accelerated tensor ops on Mac.
* **[CoreMLTools (Apple)](https://github.com)** - Official open-source Python toolkit for converting PyTorch, TensorFlow, and JAX models to run on the Apple Neural Engine (ANE) and GPU.
* **[tinygrad](https://github.com)** - Lightweight, hackable open-source deep learning framework with first-class Apple Metal and AMX acceleration.
* **[Candle (Hugging Face Rust ML)](https://github.com)** - Minimalist open-source ML framework written in Rust featuring native Apple Metal kernels for zero-Python inference.
* **[ONNX Runtime (CoreML Execution Provider)](https://github.com)** - Cross-platform open-source inference engine accelerating ONNX graphs via Apple CoreML, ANE, and Metal.

### High-Speed Apple Silicon LLM Inference Engines

* **[Rapid-MLX (raullenchai)](https://github.com)** - High-performance open-source MLX inference acceleration toolkit engineered for ultra-fast LLM serving on Apple Silicon.
* **[MLX-LM (Apple)](https://github.com-lm)** - Official open-source Python package for running, quantizing (4-bit/8-bit), and fine-tuning LLMs natively on Apple Silicon via MLX.
* **[vllm-mlx](https://github.com)** - Open-source inference engine bringing vLLM-style continuous batching, OpenAI-compatible APIs, and multimodal support to Apple Silicon.
* **[llama.cpp (Apple Metal Backend)](https://github.com)** - The foundational open-source C/C++ LLM inference engine featuring hand-tuned Metal shaders, FlashAttention, and GGUF quantization.
* **[vLLM (CPU / Metal / Apple Silicon Support)](https://github.com)** - High-throughput open-source LLM serving engine with community macOS/Apple Silicon backend support alongside CUDA/ROCm.
* **[SGLang](https://github.com)** - Fast open-source structured generation and LLM serving framework supporting RadixAttention prefix caching and local/macOS backends.
* **[Aphrodite Engine](https://github.com)** - High-throughput open-source inference engine supporting broad quantization formats and macOS/CPU/Metal execution modes.
* **[Mistral.rs](https://github.com)** - Blazingly fast open-source LLM inference engine written in Rust with native Apple Metal acceleration and In-Situ Quantization (ISQ).
* **[Anemll](https://github.com)** - Open-source project compiling open-weights LLMs to execute natively on the Apple Neural Engine (ANE) for maximum power efficiency.

### Cross-Platform Local Model Runners & Desktop AI Studios

* **[Ollama](https://github.com)** - The most popular open-source local model runner and REST server with native Apple Metal and MLX acceleration on macOS.
* **[Jan (Jan.ai)](https://github.com)** - Open-source, offline-first ChatGPT alternative running locally on Apple Silicon via llama.cpp and MLX with an OpenAI-compatible server.
* **[LocalAI](https://github.com)** - Free, open-source drop-in OpenAI API replacement supporting Metal-accelerated LLMs, Whisper audio, and image generation locally.
* **[llamafile (Mozilla Ocho)](https://github.com)** - Open-source single-file executable format bundling llama.cpp with Cosmopolitan Libc for zero-install Apple Silicon Metal inference.
* **[KoboldCpp](https://github.com)** - Self-contained open-source llama.cpp wrapper featuring native Apple Metal GPU offloading and an integrated web UI.

### Distributed Mac Clustering & Multi-Device Inference

* **[Exo](https://github.com)** - Open-source peer-to-peer framework pooling multiple Macs, iPhones, and GPUs into a unified distributed AI cluster powered by MLX and tinygrad.
* **[MLX Distributed (Thunderbolt / Ring / MPI)](https://github.io)** - Native open-source distributed communication backend in MLX enabling tensor/pipeline parallelism across clustered Mac Studios over Thunderbolt 4/5.
* **[llama.cpp RPC](https://github.com/tree/master/tools/rpc)** - Built-in open-source RPC backend allowing a primary Mac to distribute model layers across multiple Apple Silicon devices on a local network.

### Apple Silicon Fine-Tuning, Vision, Audio & Image Diffusion

* **[MLX-VLM](https://github.com)** - Open-source library built on Apple MLX for running Vision-Language Models (Qwen2.5-VL, Gemma-3, Llama-3.2-Vision, Pixtral) on Mac.
* **[MLX-Audio](https://github.com)** - Open-source Text-to-Speech (TTS), Speech-to-Text (STT), and speech-to-speech toolkit accelerated by MLX.
* **[WhisperKit (Argmax)](https://github.com)** - Open-source Swift framework pairing OpenAI Whisper with Apple Core ML and the Neural Engine for real-time on-device transcription.
* **[DiffusionKit (Argmax)](https://github.com)** - Open-source Swift and Python toolkit running Flux and Stable Diffusion natively on Apple Silicon via MLX and Core ML.
* **[Draw Things / mflux](https://github.com)** - Pure-MLX open-source implementation of Black Forest Labs' FLUX image generation models optimized for Apple Silicon unified memory.

---

## Contributing

Contributions are welcome! Feel free to open a Pull Request to add more open-source Apple Silicon ML acceleration frameworks, MLX libraries, Metal kernels, or distributed Mac inference tools.

1. Fork the repository.
2. Add your project under the appropriate category with a concise description.
3. Submit a Pull Request.

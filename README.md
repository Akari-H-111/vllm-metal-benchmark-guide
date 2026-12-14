# vLLM Metal · When requests arrive together

In a closed loop, equal-length replies can finish together. The next requests arrive in a burst, increasing time to first token (TTFT).

**Illustrated PDF** · [English](guides/vLLM-Metal-Guide-en.pdf) · [繁體中文](guides/vLLM-Metal-Guide-zh-TW.pdf) · [日本語](guides/vLLM-Metal-Guide-ja.pdf)

![Contributor-reported median TTFT on M5 Pro, Qwen3-4B target only. Fixed 128 vs varied 64–192 output tokens at concurrency 1 took 54 vs 53 ms, and at concurrency 4 took 340 vs 104 ms.](assets/ttft.svg)

[Run the comparison](protocol.md) · [Contributor measurements #1540](https://github.com/vllm-project/vllm-metal/issues/1540) · [Upstream macOS guide](https://github.com/vllm-project/vllm-metal/blob/b04459a/docs/benchmarking-macos.md#L34-L48)

Independent guide. M2 untested.

# Does your client send requests in bursts?

Start with target-only decoding. At concurrency 1, no two requests compete for a newly freed slot. At concurrency 4, check whether the client refills several slots at once.

## Change one variable

Use a warmed server with a sequence limit of at least 4. Replay the same prompts at each concurrency. With streaming enabled, temperature 0 and EOS ignored, run fixed → varied → varied → fixed. Send 12 × concurrency requests per run, replacing each completion immediately.

For the random dataset in `vllm bench serve`, add these shared arguments to the [upstream command](https://github.com/vllm-project/vllm-metal/blob/b04459a/docs/benchmarking-macos.md#L26-L54), replacing duplicate flags. Set `--max-concurrency` and `--num-prompts` to 1 and 12, then 4 and 48.

```sh
--dataset-name random --random-input-len 256 --random-output-len 128 \
--request-rate inf --ignore-eos --temperature 0 --seed 713
```

| Output cap | Use one argument per run |
| --- | --- |
| Fixed at 128 | `--random-range-ratio 0` |
| Uniform from 64 to 192 | `--random-range-ratio '{"input": 0, "output": 0.5}'` |

Verify actual lengths by request ID. Both settings have the same expected output length, but sample averages can differ.

## Read the result

1. Timestamp submissions with a monotonic clock. Sort them and count the fraction of adjacent gaps at or below 20 ms. Record server arrivals separately if available.
2. Compare that fraction with median and p95 TTFT for each run. A rise in both with fixed outputs suggests synchronization. Check failures and output tokens/s separately.
3. If testing speculative decoding, replay the same prompt and cap pairs in both modes. Repeat with representative traffic before drawing conclusions.

## Trace the numbers

The [README chart](README.md) uses the rounded 4B medians published by ahlag in [issue #1540](https://github.com/vllm-project/vllm-metal/issues/1540). The [custom client](https://github.com/ahlag/dflash-metal-phase-timing/tree/22087c37426fbe7a3408a69d17a08fc45e24219a/lockstep) used `spec_bench` prompts and 4-bit Qwen3 on M5 Pro.

The CLI exercise above adapts [merged documentation PR #1554](https://github.com/vllm-project/vllm-metal/pull/1554). The same contributor used the same M5 Pro with Qwen3-8B and random inputs. At concurrency 4, [the CLI runs](https://github.com/ahlag/dflash-metal-phase-timing/tree/67e4aa87e315a28b174bfb75cca8c13b113436bc/lockstep/results/bench-serve) averaged 570 vs 212 ms across two run medians, while output throughput fell from 172.1 to 160.8 tokens/s.

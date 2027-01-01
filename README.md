<p align="center">
  <img src="assets/badges/icon.png" width="180" alt="Kintsugi Engine">
</p>

<h1 align="center">Kintsugi Engine: DeepSeek V4.1 Flash At 24 tok/s On A 24 GB Mac</h1>

<p align="center">
  <b>DeepSeek V4.1 Flash (UD-IQ1_S, ~233 GB) on Apple M5, 24 GB unified memory.</b><br>
  Native Metal 4. Private, free and 100% offline.
</p>

## Speeds

Same machine, same model, same seven tasks. Apple M5, 10-core CPU / 10-core GPU,
24 GB. DeepSeek V4.1 Flash 1214, UD-IQ1_S, 16,384 context, single stream,
thinking off. Generation tok/s.

| Engine | Chinese | English | Chat | HTML | All | Total time |
|---|---:|---:|---:|---:|---:|---:|
| **Kintsugi R71** | **18.51** | **22.12** | **19.41** | **30.38** | **23.93** | **77.06 s** |
| LocalMaxxer 0.4.0 (11 GiB budget) | 7.91 | 7.15 | 7.84 | 8.42 | 7.99 | 452.10 s |
| MacSeek (1.25 GiB cache) | 3.89 | 3.26 | 3.67 | 2.78 | 2.99 | 1,020.17 s |
| Flash Engine | 1.46 | 1.49 | 1.47 | 1.56 | 1.53 | 2,047.75 s |
| llama.cpp | 0.80 | 0.79 | 0.80 | 0.74 | 0.76 | 4,012.22 s |

First-token median: Kintsugi **1.69 s**, MacSeek 8.29 s, Flash Engine
11.27 s, llama.cpp 24.38 s.

LocalMaxxer 0.4.0 only completed the tasks with an 11 GiB GPU budget;
default, 8, 12 and 16 GiB budgets failed to load or hit swap protection.

## How It Works

Native Metal 4 backend, not a Vulkan/MoltenVK wrapper. Handwritten `.metal`
shaders run the routed-expert and attention kernels. The CPU coordinates
sampling, expert loading, and part of the expert work, overlapping GPU work
through shared events.

- **Hot expert cache** — frequently used experts stay resident
- **Stand-in experts** — approximate substitutes avoid SSD stalls
- **Drafter** — speculative decoding, draft tokens verified in batch
- **Fly scheduling** — CPU expert work overlaps GPU layers
- **Engram reads** — cached n-gram memory for predictable spans

Stand-in and Turbo approximations trade output fidelity for speed.
Quality is not identical to a full-precision run.

## Requirements

| Requirement | Mac |
|---|---|
| Chip | Apple M5 (tested), Metal 4.0 |
| Memory | 24 GB unified (tested) |
| System | macOS 26.4 or newer |
| Storage | SSD with ~233 GB for the model |

## Build

Rust, Xcode / Metal toolchain.

```sh
cargo build --release --features native-metal
```

## Status

Experimental. Speeds are a single run per configuration on one machine.

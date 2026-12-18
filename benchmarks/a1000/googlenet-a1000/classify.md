# GoogLeNet · `googlenet-a1000`

Image classification · NX-3 (A1000) · BSTNNX `8.3.1-de1720ad` · model `googlenet`

## Test environment

| Item | Value |
|---|---|
| Board | Kalos · NX-3 (A1000) |
| System | BST OS `2.1.0_20261117-001338_371859`, kernel `5.10.59+2.0.0-rt52` |
| Runtime | libbsnnrt `0.13.0`, bstnpu `0.1.5`, firmware `master-v8.0.0`, auto engine |
| Tool | `tools/bench/bsnn_bench` (native C++17 build) |
| Method | Random input, batch 1. One untimed warm-up. Each of three rounds averages N synchronous `bsnn_run` + `bsnn_wait` calls. Report the median of the round means. Exclude input copies, explicit memory synchronization, CPU preprocessing and postprocessing. |
| Round length | A separate probe selects 50, 20, 8 or 3 calls per round at thresholds of 15, 80 and 300 ms. |
| Stability | Separate back-to-back run for at least 5 seconds after timing. |
| Date | 2026-12-18 |

## Results

| Item | Value |
|---|---|
| Timing status | Completed |
| Latency (median) | **1.535 ms** (rounds: 1.536, 1.535, 1.533 ms, 50 inferences per round) |
| Equivalent rate | **651.53 FPS** |
| Probe latency | 1.560 ms |
| NPU memory | 6.9 MiB (weights 6.4 MiB, internal 0.3 MiB, I/O 0.2 MiB) |
| Stability | 3160 inferences in 5.00 s, 0 failures |
| Model UID | `0x0847052a` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

### Previously reported accuracy

| Metric | Value |
|---|---|
| Accuracy (whole model, INT8) | Top-1 / Top-5 (%) 55.0 / 78.0 on ImageNet-1k val (100 images) |
| FP32 reference (ONNX Runtime, same images) | Top-1 / Top-5 (%) 57.0 / 77.0 |

## Inputs and outputs

| Tensor | Shape | Type | Format | Layout |
|-|-|-|-|-|
| input `images` | 1x3x224x224 | UINT8 | RGB888P | WHD |
| outputs | 1 tensor | | | |

## Package

Directory `model/a1000/googlenet-a1000/`, compiled from [`conversion/configs/a1000/googlenet-a1000/classify.yaml`](../../../conversion/configs/a1000/googlenet-a1000/classify.yaml).

| File | Size (bytes) | SHA256 |
|-|-:|-|
| `googlenet.ModelGraph.bin` | 56 | `bfad4020b9e4489129fac7775a1e6af2d8dad6419671103a7db2712247825c08` |
| `googlenet.ModelGraph.bin.txt` | 770 | `f9f55ecc3dc81ac44e66051fa8c3a246cb6d36961e4ed7f5a3b3e3d8443b4bd5` |
| `googlenet.meta` | 1,545 | `407c4fc92187137e67c336cef5287207f434767af0ccc444808e6323e6aa4f04` |
| `googlenet.sdag.bin` | 9,216 | `5700abe060ead60b3bc22d6f6f724e171790fbe617ec0bdcacd22f84bc6f2d3a` |
| `weights.bin` | 6,738,624 | `ec6ebf4e0aba82c2bc3f7938c70c9ca3702e930f156e0b06e0edcd591a38e090` |

## Reproduce

On the board, from the repository root:

```bash
sh tools/verify.sh --chip a1000 googlenet
sh tools/benchmark.sh googlenet --chip a1000
```

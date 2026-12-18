# GoogLeNet · `googlenet-c1200`

Image classification · NX-5 (C1200) · BSTNNX `8.3.1-de1720ad` · model `googlenet`

## Test environment

| Item | Value |
|---|---|
| Board | Aura · NX-5 (C1200) |
| System | BST OS `V2.1.1_20261210-224245_391612`, kernel `6.1.64-rt17` |
| Runtime | libbsnnrt `0.13.0`, bstnpu `0.2.3`, firmware `master-v8.0.0`, auto engine |
| Tool | `tools/bench/bsnn_bench` (native C++17 build) |
| Method | Random input, batch 1. One untimed warm-up. Each of three rounds averages N synchronous `bsnn_run` + `bsnn_wait` calls. Report the median of the round means. Exclude input copies, explicit memory synchronization, CPU preprocessing and postprocessing. |
| Round length | A separate probe selects 50, 20, 8 or 3 calls per round at thresholds of 15, 80 and 300 ms. |
| Stability | Separate back-to-back run for at least 5 seconds after timing. |
| Date | 2026-12-18 |

## Results

| Item | Value |
|---|---|
| Timing status | Completed |
| Latency (median) | **1.286 ms** (rounds: 1.287, 1.282, 1.286 ms, 50 inferences per round) |
| Equivalent rate | **777.86 FPS** |
| Probe latency | 1.334 ms |
| NPU memory | 7.2 MiB (weights 6.4 MiB, internal 0.6 MiB, I/O 0.2 MiB) |
| Stability | 3828 inferences in 5.00 s, 0 failures |
| Model UID | `0xbb230b98` |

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

Directory `model/c1200/googlenet-c1200/`, compiled from [`conversion/configs/c1200/googlenet-c1200/classify.yaml`](../../../conversion/configs/c1200/googlenet-c1200/classify.yaml).

| File | Size (bytes) | SHA256 |
|-|-:|-|
| `googlenet.ModelGraph.bin` | 56 | `bfad4020b9e4489129fac7775a1e6af2d8dad6419671103a7db2712247825c08` |
| `googlenet.ModelGraph.bin.txt` | 770 | `f9f55ecc3dc81ac44e66051fa8c3a246cb6d36961e4ed7f5a3b3e3d8443b4bd5` |
| `googlenet.meta` | 1,544 | `ce1d0578fde1239f3264fe33df94615bbde746897c0e6ac955892f8822e39eb8` |
| `googlenet.sdag.bin` | 8,960 | `7614c4fb207e5abff08a69ff95942c659aa3aa2286a5e63583251d54fcb87e35` |
| `weights.bin` | 6,737,280 | `2d31a05d18708ba37ee760139d8066a0729319f609e7b17e08970cefbc93d04e` |

## Reproduce

On the board, from the repository root:

```bash
sh tools/verify.sh --chip c1200 googlenet
sh tools/benchmark.sh googlenet --chip c1200
```

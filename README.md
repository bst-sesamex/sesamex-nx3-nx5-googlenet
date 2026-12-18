English | [简体中文](./README_cn.md)

# GoogLeNet

Target platforms are NX-3 (Kalos board, A1000 chip) and NX-5 (Aura board, C1200 chip).

ImageNet-1k image classification with GoogLeNet (torchvision weights). The models are compiled with BSTNNX 8.3.1 for Black Sesame NX-3 (A1000) and NX-5 (C1200); this repository provides the compiled packages, Python and C++ samples, conversion configs and test reports.

## Overview

- **Task**: Image classification
- **Paper**: https://arxiv.org/abs/1409.4842
- **Upstream**: [pytorch/vision](https://github.com/pytorch/vision)
- **Toolchain**: BSTNNX 8.3.1 (`8.3.1-de1720ad`)
- **Board runtime**: libbsnnrt 0.13.0
Training code is not part of this repository.

### Deployment notes

- Input: short side resized to 224, center crop 224x224, BGR planar uint8. The NPU input stage converts BGR to RGB and applies the ImageNet normalization, so the runtime does no color conversion.
- Output: 1000 INT8 logits; softmax and Top-K run on the CPU.

### Upstream pretrained weights

- PyTorch `torchvision` official weights (`GoogLeNet_Weights.IMAGENET1K_V1`): https://download.pytorch.org/models/googlenet-1378be20.pth (source: https://github.com/pytorch/vision)

## Supported models

| Model | Task | Input | Parts | NX-3 (A1000) equivalent FPS | NX-5 (C1200) equivalent FPS |
|-|-|-|-:|-:|-:|
| `googlenet` | Image classification | 1x3x224x224 | 1 | [651.53](benchmarks/a1000/googlenet-a1000/classify.md) | [777.86](benchmarks/c1200/googlenet-c1200/classify.md) |

Each package runs with random inputs and batch size 1. After one warm-up, a monotonic clock on the board measures only `bsnn_run` and `bsnn_wait`. Input copies, explicit memory synchronization and CPU pre- and post-processing are excluded. Each of three rounds averages N calls. The reported latency is the median of the three round means. Equivalent FPS is 1000 divided by latency in milliseconds. Single-package rates use the unrounded latency. Split-model sums use the displayed millisecond values. Stability is measured separately. [Method](./evaluator/README.md)

## Accuracy

| Model | Dataset | Metric | FP32 (ONNX Runtime) | NX-3 (A1000) INT8 | NX-5 (C1200) INT8 |
|-|-|-|-:|-:|-:|
| `googlenet` | ImageNet-1k val (100 images) | Top-1 / Top-5 (%) | 57.0 / 77.0 | 55.0 / 78.0 | 55.0 / 78.0 |

INT8 results are measured on the boards; the FP32 reference runs the float ONNX model in ONNX Runtime on the same images. Where the dataset column names a subset, the figures compare INT8 with FP32 and are not comparable with full-set results published upstream. Image lists and commands are in [evaluator/README.md](./evaluator/README.md).

## Model packages

| Chip | Model | Package directories (execution order) | Size | Config | Report |
|-|-|-|-:|-|-|
| A1000 | `googlenet` | `googlenet-a1000` | 6.4 MiB | [1](conversion/configs/a1000/googlenet-a1000/classify.yaml) | [1](benchmarks/a1000/googlenet-a1000/classify.md) |
| C1200 | `googlenet` | `googlenet-c1200` | 6.4 MiB | [1](conversion/configs/c1200/googlenet-c1200/classify.yaml) | [1](benchmarks/c1200/googlenet-c1200/classify.md) |

The model packages are stored in this repository under `model/<chip>/<package>/` and can be used on the board right after cloning. Run `sh tools/verify.sh --chip <chip> <model>` to check every file against the SHA256 in `manifest.yaml`.

## Layout

```text
.
├── README.md / README_cn.md
├── LICENSE                                # MIT
├── manifest.yaml                          # model index and per-file SHA256
├── model/<chip>/<package>/                # compiled model packages
├── conversion/                            # export scripts and compile configs
├── benchmarks/<chip>/<package>/<task>.md  # per-package test report
├── runtime/{common,cpp,python}/           # Python and C++ samples, shared headers
├── evaluator/                             # benchmark and accuracy instructions
├── test_data/                             # sample inputs and reference outputs
├── tools/                                 # zoo.py, verify / run / benchmark scripts, bsnn_bench
```

## Quick start

Requirements on the board: libbsnnrt 0.13.0 with PyBSNN, Python 3 with numpy, opencv-python and PyYAML, and g++ / CMake for the C++ sample.

Check the board installation with `python3 -c "import pybsnn"`. To install PyBSNN, obtain a wheel matching the board image, Python ABI and libbsnnrt from the corresponding SDK release. Copy it to the board. The repository does not include a wheel.

```bash
read -r -p "PyBSNN wheel path: " PYBSNN_WHEEL
sh tools/install_pybsnn.sh "$PYBSNN_WHEEL"
```

```bash
# On the board, from the repository root (use --chip a1000 on NX-3)
python3 tools/zoo.py list
sh tools/verify.sh --chip c1200 googlenet
sh tools/run.sh googlenet --chip c1200
sh tools/benchmark.sh googlenet --chip c1200

# Python sample (PyBSNN)
(cd runtime/python && python3 pybsnn_demo.py)

# C++ sample (native build on the board)
sh tools/build.sh
(cd runtime/cpp && bash run_demo.sh)
```

To compile the models yourself, see [conversion/README.md](./conversion/README.md).

## License

The code and documentation in this repository are licensed under the MIT License, see [LICENSE](./LICENSE).

The models are derived from the third-party projects and datasets below. Use and redistribution of the compiled models must also follow their licenses:

| Component | Source | License |
|-|-|-|
| Model code and weights | [pytorch/vision (torchvision)](https://github.com/pytorch/vision) | BSD-3-Clause |
| Training data | [ImageNet-1k (non-commercial research use)](https://image-net.org/download) | Non-commercial research |

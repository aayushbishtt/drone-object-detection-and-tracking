# NightSight-Lite: drone object detection and tracking at night, on a CPU

**A 9.4 M-parameter detector that finds vehicles, two-wheelers, ships, planes and drones only 7–12 pixels wide in low-light drone video, tracks them, and runs at ~27 ms per frame on a laptop CPU. It is quantized to INT8 (10 MB) and ported to C++ as a ROS 2 node.**

Personal R&D project, Dec 2026. Public datasets only; detection and tracking only. *This repository is a project showcase: the source code is private and available on request.*

## Demos

All three clips are **held-out sequences the model never saw in training**, run by the shipped INT8 model on a MacBook Air M4 CPU. Every box shows the class and the model's confidence. The bottom-right inset is a zoom on the smallest tracked object, for viewing only.

**1 · Night road: cars and two-wheelers** (mean brightness 43/255; the view is brightened for display, the model sees the raw frame)

<!-- On github.com: edit this file, delete this comment and drag media/1_night_road.mp4 here (GitHub turns it into a player). -->
![Night road demo](media/1_night_road.gif)

**2 · Maritime: small boats at sea**

<!-- drag media/2_maritime.mp4 here -->
![Maritime demo](media/2_maritime.gif)

**3 · Counter-UAS: a small drone against the sky**

<!-- drag media/3_drone.mp4 here -->
![Drone demo](media/3_drone.gif)

## The problem

Small drones usually carry one cheap camera and no GPU. At night that camera gives dark, noisy frames. At surveillance altitude most objects of interest are a handful of pixels, which is where standard detectors fail. The question: **how far does a small RGB model get on that footage, and how cheaply can it run on a CPU?**

## Results

| | |
|---|---|
| **Detection** (RGBT-Tiny test set, 12,590 frames, the dataset paper's protocol) | **32.5 AP** with 9.4 M parameters: above Cascade R-CNN (30.1, 69 M), DDQ (31.5) and RFLA (32.1); below DINO (34.7, 98 M) and DiffusionDet (38.4, 151 M) |
| **Speed** (CPU, batch 1, 640×512) | **26–28 ms/frame** detector + tracker: per-clip medians of the three demos (MacBook Air M4, INT8, ONNX Runtime 1.32, 4 threads). On a plain ARM CPU, INT8 runs **3.0× faster** than FP32 |
| **Compression** | INT8: 37.9 → **10.2 MB**, accuracy cost 0.4 AP50 |
| **Tracking** (10 held-out sequences) | BoT-SORT with a tiny-object distance (NWD): IDF1 0.62 → **0.65**, identity switches **179 → 73**; at night IDF1 0.43 → **0.51** |
| **C++ / ROS 2** | C++17 detector node; output matches the Python reference on **7,038 of 7,039** boxes |
| **Night, first version** | Vehicle detection at night: off-the-shelf model 0.16 mAP50 → **0.68** after training on realistically degraded frames |

## How it works

![Architecture](media/architecture.png)

- **Detector:** YOLO11s, a one-stage, anchor-free CNN. A backbone extracts features at strides 8, 16 and 32; an FPN + PAN neck fuses fine detail with context. Three decoupled heads predict boxes (distribution focal loss) and 9 class scores. The stride-8 map carries the tiny objects: one cell is about one object.
- **Training data:** three public datasets (RGBT-Tiny, DroneVehicle, VisDrone) mapped to one 9-class taxonomy. A **masked multi-source loss** lets each dataset train only the classes it labels, so a bike that one dataset never labels isn't learned as "background".
- **Night realism:** bright training frames are darkened in linear light, blurred, and given Poisson–Gaussian sensor noise and JPEG compression. Test frames keep only real night.
- **Deployment:** ONNX → static INT8 quantization (ONNX Runtime, QDQ), with calibration done in chunks to fit a 16 GB laptop. A C++ / ROS 2 Jazzy node publishes `vision_msgs/Detection2DArray`, built and tested in Docker.
- **Tracking:** BoT-SORT with camera-motion compensation. For 10 px objects, IoU drops to zero after a few pixels of motion, so tracks are associated with a Gaussian (normalized Wasserstein) distance instead.

## Engineering practice

- **Evaluation I can defend:** the paper's metric re-implemented from the authors' code, and published baselines compared like for like. Model choices are made by **3-fold cross-validation over whole video sequences**, never on the test set.
- **Negative results reported:** a thermal-camera fallback, thermal + visible fusion, zoom-crop training and a P2 detection head were each tested and rejected with numbers. One model choice that used the test set is disclosed as such.
- **Benchmarks** report median and spread over repeated runs, with machine, runtime version and thread count.
- **Training** on a university SLURM GPU cluster (V100); unit tests for every module, plus a "tiny overfit" smoke test for every training stage.

## What I learned

1. **A validation split must be large enough for every class you decide on.** Ten sequences with 2–12 objects per rare class picked the wrong model; cross-validation over sequences fixed the process.
2. **Diagnose before fixing.** Splitting misses into missed / low confidence / box off / wrong class showed two-wheelers fail for lack of pixels, not light.
3. **INT8 speed depends on the CPU.** INT8 is *slower* than FP32 on macOS (whose FP32 kernels use the M4's matrix unit) and 3× *faster* on a plain ARM core. Benchmark on the hardware you deploy on.
4. **Compare strategies on one ground truth.** Scoring each camera against its own labels made a thermal fallback look useful; one shared reference showed it never helped.

## Stack

PyTorch · Ultralytics YOLO11 · ONNX Runtime (FP32 / INT8 QDQ) · C++17 · OpenCV · ROS 2 Jazzy · Docker · SLURM · pytest · uv

## Data and credits

RGBT-Tiny (Ying et al., arXiv 2406.14482), DroneVehicle (Sun et al., IEEE T-CSVT 2022; CC BY-NC-SA) and VisDrone2019-DET (Zhu et al.). The demo frames come from RGBT-Tiny and are shown for non-commercial portfolio use. Detector framework: Ultralytics YOLO11.

*Code, full results tables and a walkthrough are available on request.*

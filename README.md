<h1 align="center">SortSense</h1>

<p align="center"><b>Real-time waste sorting with on-device computer vision.</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/status-actively%20developed-22d3ee?style=flat-square">
  <img src="https://img.shields.io/badge/license-MIT-3b82f6?style=flat-square">
  <img src="https://img.shields.io/badge/runtime-on--device%20%2F%20edge-7c3aed?style=flat-square">
  <img src="https://img.shields.io/badge/tests-18%2F18%20passing-16a34a?style=flat-square">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/ONNX%20Runtime-005CED?style=flat-square&logo=onnx&logoColor=white">
</p>

<p align="center">
  <img src="assets/pipeline.png" alt="SortSense pipeline: detect, gate, classify, decide, log" width="100%">
</p>

---

SortSense is an end-to-end pipeline that turns a single camera frame into a sorting decision &mdash; object detection, waste-category classification, and a cost-aware policy that decides whether to trust the prediction or reject it &mdash; designed to run fully on-device on embedded hardware (Jetson-class SBCs), with no cloud round-trip required for the sorting decision itself.

This repository is a curated, from-scratch write-up of the system's architecture and engineering process. It deliberately does **not** include the trained model weights, the calibrated production thresholds, the training dataset, or deployment-specific configuration &mdash; those are the parts that took the most iteration to get right, and stay private for now.

---

## Why this exists

Recycling contamination &mdash; the wrong material in the wrong bin &mdash; is one of the main reasons collected waste ends up in landfill instead of being recycled. A sorting assistant that gives real-time feedback at the point of disposal, *before* contamination happens, is cheap to deploy compared to sorting-facility infrastructure, and can run on low-cost embedded hardware.

---

## Getting started

**Just want to see real code run, no setup?**

```bash
git clone https://github.com/XYZ-edm/sortsense.git
cd sortsense
python3 showcase/test_camera_reconnect.py
```

Three tests, standard library only, no dependencies to install &mdash; see [Code you can actually read](#code-you-can-actually-read) below for what it's actually checking.

**Want the full picture first?** Keep scrolling: [Results](#results) has the numbers, [Architecture](#architecture) has the pipeline shape, and [Engineering notes](#engineering-notes) has the decisions behind it.

**Company or researcher interested in a field trial or collaboration?** Reach out &mdash; contact details are on the [profile README](https://github.com/XYZ-edm).

---

## Results

| Measurement | Value |
|---|---|
| Classifier, 6 classes, frozen test set | **macro-F1 0.968 &plusmn; 0.010** across 3 seeds |
| Detector hit-rate, after backbone migration | **88.8%** (up from 81.2%) |
| Contamination rate vs. naive top-1 decision | **&minus;68%** |
| Average decision cost vs. naive top-1 | **&minus;44%** |
| Cost paid for it: rejection rate | **+51%** (deliberate) |
| Automated regression suite | **18 / 18 passing**, one command, on both the Mac and the Jetson |
| Unattended camera loop | 3000-frame soak, no sustained RSS growth |
| End-to-end loop on Jetson Orin Nano (TensorRT FP32) | **25 frames/s** at 1280×720 |
| Classifier latency on Jetson | 6.3 ms TensorRT FP32 · 15.3 ms PyTorch CUDA · 125 ms CPU |
| **Accuracy on real webcam photos** (98 crops, not a curated set) | **≈ 51%** |

All figures come from my own evaluation, not a public benchmark. The first rows are measured on a curated test set; the last row is measured on real photos taken with my own webcam, and the gap between the two is the main open problem. See [Known limits](#known-limits).

---

## Architecture

```
camera frame
     |
     v
[ 1. Detector ]          class-agnostic object detection (YOLOX, Apache-2.0
     |                   license -- chosen deliberately over YOLOv8/AGPL for
     |                   commercial-use compatibility, see engineering notes)
     v
[ 2. Stability &         rejects transient/blurry frames; only a
     presence tracker ]  temporally-stable, well-formed crop proceeds
     |
     v
[ 3. Classifier ]        waste-category classification (6 classes) on the
     |                   cropped region
     v
[ 4. Decision policy ]   asymmetric confidence thresholds, calibrated
     |                   per-class to weigh "false accept" (contamination)
     |                   against "false reject" (missed recyclable)
     v
[ 5. Crop logger ]       every processed frame, accepted or rejected, is
                         logged locally with its metadata from day one, so
                         real-world data exists before any cloud or active-
                         learning layer is built on top of it
```

Each stage is a separate, independently testable module. The detector and classifier are swappable behind a thin adapter interface &mdash; the project migrated detector backbones once already without touching the decision logic downstream.

---

## Engineering notes

<details open>
<summary><b>Detector license migration</b></summary>

<br>

The initial detector choice (YOLOv8) carries an AGPL-3.0 license, incompatible with a closed-source commercial product. Migrated to YOLOX (Apache-2.0) behind a class-agnostic adapter: six downstream consumer modules updated, core product logic (crop quality control) untouched. Hit-rate improved as a side effect, ~88.8% vs ~81.2% on an internal detection sample.

The lesson worth keeping: the adapter boundary was drawn before it was needed, which is why swapping the backbone was a six-file change instead of a rewrite.

</details>

<details>
<summary><b>Asymmetric decision thresholds, not one confidence cutoff</b></summary>

<br>

Treating every misclassification as equally costly is wrong here. A contaminated recyclable stream is more expensive to fix downstream than a recyclable item conservatively routed to "unsure." Thresholds are calibrated per class against a declared cost asymmetry, trading a higher rejection rate for a large drop in contamination rate.

</details>

<details>
<summary><b>6 explicit classes, not 5 classes plus a rejection bucket</b></summary>

<br>

Tested both formulations rather than assuming. Residual waste turned out to have its own visual signature &mdash; it is not simply "low confidence on everything else." The rejection-based formulation was roughly 4.5&times; worse at equivalent coverage, so the explicit sixth class stayed.

</details>

<details>
<summary><b>Data logging before any cloud or ML-ops layer</b></summary>

<br>

Crop capture and local logging were deliberately built before any cloud upload or active-learning pipeline, specifically so real operating data would exist before betting engineering time on infrastructure for data that did not exist yet.

An internal review later flagged that some downstream infrastructure had been built ahead of data volume anyway. That was documented, deprioritised, and corrected &mdash; a useful lesson in sequencing that is more valuable than pretending it did not happen.

</details>

<details>
<summary><b>Camera-loop hardening</b></summary>

<br>

Long-running unattended operation needs to survive a camera dropping out. Reconnection uses exponential backoff with a bounded retry count, tested with dependency-injected fakes so the failure paths are exercised without a real camera. A dedicated stress harness cycles real images through the full production pipeline for thousands of iterations, sampling RSS to catch slow leaks a short interactive session would never reveal.

</details>

<details>
<summary><b>Label quality auditing</b></summary>

<br>

The full dataset was audited for label noise and corrections were applied by hand rather than trusted to an automated pass. Dominant failure mode: glossy and laminated packaging read as paper. Ambiguous cases that needed a domain rule rather than a judgement call were left explicitly open instead of being silently resolved.

</details>

<details>
<summary><b>Testing</b></summary>

<br>

Every module has direct-assert tests, run with one command. No pytest dependency &mdash; a single script discovers and runs every `test_*.py` module and reports pass/fail counts, intentionally simple so it is obvious what is and is not covered.

The **18 / 18** figure is that suite in the full private repository. What ships *here* is one of those tests, runnable standalone (see [Code you can actually read](#code-you-can-actually-read) below), so the style of the testing is inspectable rather than merely asserted.

</details>

---

## Code you can actually read

Architecture diagrams are cheap. `showcase/` contains standalone, dependency-free versions of three pieces of the pipeline where the engineering decision is the interesting part &mdash; readable in a few minutes each, with the calibrated constants stripped out and said so in the docstring:

| File | What it shows |
|---|---|
| [`decision_policy.py`](showcase/decision_policy.py) | The asymmetric per-class threshold pattern &mdash; the *shape* of the solution, without the calibrated numbers |
| [`box_stability_tracker.py`](showcase/box_stability_tracker.py) | The temporal gate: one crop released per episode, only once the box holds still |
| [`camera_reconnect.py`](showcase/camera_reconnect.py) | Bounded exponential-backoff reconnection, with no leaked handles on the failure path |

The last one ships with its tests, and they run on a clean Python 3 with nothing installed:

```bash
python3 showcase/test_camera_reconnect.py
```

```
>>> PASS: succeeds on second attempt, correct exponential backoff
>>> PASS: dead handle released before retry, no leaked handles
>>> PASS: all attempts exhausted -> None, no abandoned handles
>>> 3/3 TEST PASS
```

Note what is being tested: not the happy path, but handle leaks and exhausted retries &mdash; injected fakes stand in for the camera, which is why the failure paths can be exercised at all.

---

## Known limits

Stated plainly, because a metric without a caveat is marketing:

- The decision thresholds are calibrated **and** evaluated on the same validation split. That is an optimistic upper bound, not evidence of generalisation. Re-validation against live field data is queued.
- The cost asymmetry driving those thresholds is a declared assumption, not yet confirmed with a real waste-management operator.
- **The classifier does not yet generalise to real photos**: about 97% macro-F1 on the curated test set, about 51% top-1 on real webcam crops. Two geometric explanations (aspect-ratio squashing, tight crops) were tested and ruled out; the cause is photographic (light, background, real objects). The prototype now keeps camera and plate in fixed positions; the next step is a benchmark on real objects split by object, not by photo.
- TensorRT FP16 is faster but flipped 1 decision in 121 compared with the PyTorch model, so production runs FP32.
- Known detection failure modes, inherited from the pre-trained detector's distribution: unstructured piles (confirmed on an external dataset) and objects filling the entire frame. Transparent glass, suspected at first, was not confirmed.

---

## Status

Actively developed. The full pipeline runs on the Jetson with TensorRT and a real camera. The physical prototype is built: a rotating and tilting plate, driven by the decisions of the Jetson, drops real objects into four bags. The camera reads printed markers to bring the plate back level.

---

## License

MIT &mdash; see [LICENSE](LICENSE). Model weights, calibrated thresholds, and training data are not included in this repository.

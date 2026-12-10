<!-- PAI-SG-LINKS:BEGIN -->
## Project Links

- [Project Portal](https://statera-workshop.github.io/#repo-mot_tbd_sparsetrack)
- [Statera Workshop Portal](https://statera-workshop.github.io/)
<!-- PAI-SG-LINKS:END -->

# MOT_TbD_SparseTrack

**SparseTrack** - online multi-object tracking by detection on
KITTI-MOTS (box level, car / pedestrian).

- Paper: Liu et al., IEEE TCSVT 2025; official code: `hustvl/SparseTrack`
- Principle: pseudo-depth decomposition of dense scenes into sparse subsets, ByteTrack-style matching per level
- Implementation: common/mot/trackers_v12.py (`sparsetrack`)
- Verification: **Full verification** (MOT v1.2 protocol).

### Results (SparseTrack, KITTI-MOTS val, full verification)

| run | HOTA | DetA | AssA | MOTA | IDF1 | IDSW | car HOTA | pedestrian HOTA | tracker ms | causal |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cascade_rcnn_reid | **0.608** | 0.564 | 0.659 | 0.652 | 0.740 | 96 | 0.688 | 0.529 | 1.54 | OK |
| libra_rcnn_reid | **0.588** | 0.555 | 0.627 | 0.608 | 0.714 | 149 | 0.697 | 0.478 | 1.65 | OK |
| faster_rcnn_reid | **0.578** | 0.539 | 0.623 | 0.633 | 0.729 | 116 | 0.691 | 0.465 | 1.60 | OK |
| dynamic_rcnn_reid | **0.573** | 0.539 | 0.610 | 0.627 | 0.715 | 116 | 0.667 | 0.478 | 1.59 | OK |
| atss_reid | **0.513** | 0.459 | 0.576 | 0.535 | 0.652 | 82 | 0.627 | 0.399 | 1.55 | OK |
| retinanet_reid | **0.511** | 0.455 | 0.576 | 0.533 | 0.662 | 75 | 0.605 | 0.416 | 1.53 | OK |
| gfl_reid | **0.496** | 0.427 | 0.578 | 0.484 | 0.619 | 68 | 0.610 | 0.383 | 1.44 | OK |
| v6_reid | **0.493** | 0.430 | 0.567 | 0.511 | 0.630 | 70 | 0.630 | 0.355 | 1.50 | OK |
| tood_reid | **0.484** | 0.405 | 0.580 | 0.459 | 0.604 | 58 | 0.616 | 0.352 | 1.49 | OK |
| x_reid | **0.465** | 0.398 | 0.546 | 0.471 | 0.606 | 61 | 0.619 | 0.311 | 1.48 | OK |
| ppyoloe_reid | **0.462** | 0.412 | 0.523 | 0.478 | 0.578 | 91 | 0.652 | 0.272 | 1.56 | OK |
| fcos_reid | **0.462** | 0.396 | 0.541 | 0.459 | 0.569 | 57 | 0.572 | 0.351 | 1.51 | OK |
| v10_reid | **0.442** | 0.376 | 0.525 | 0.439 | 0.558 | 76 | 0.591 | 0.293 | 1.44 | OK |
| deformable_detr_reid | **0.439** | 0.383 | 0.506 | 0.455 | 0.581 | 72 | 0.541 | 0.336 | 1.48 | OK |
| rtmdet_reid | **0.438** | 0.362 | 0.533 | 0.423 | 0.554 | 63 | 0.603 | 0.273 | 1.42 | OK |
| v9_reid | **0.434** | 0.358 | 0.532 | 0.415 | 0.536 | 54 | 0.599 | 0.270 | 1.42 | OK |
| v8_reid | **0.425** | 0.349 | 0.523 | 0.404 | 0.528 | 65 | 0.606 | 0.244 | 1.43 | OK |
| x2_reid | **0.424** | 0.357 | 0.505 | 0.419 | 0.547 | 53 | 0.599 | 0.249 | 1.45 | OK |
| v11_reid | **0.410** | 0.331 | 0.515 | 0.378 | 0.495 | 57 | 0.613 | 0.207 | 1.44 | OK |
| v12_reid | **0.405** | 0.317 | 0.525 | 0.358 | 0.491 | 64 | 0.581 | 0.230 | 1.40 | OK |
| v13_reid | **0.356** | 0.287 | 0.461 | 0.330 | 0.424 | 59 | 0.582 | 0.129 | 1.42 | OK |
| fairmot | **0.352** | 0.270 | 0.464 | 0.329 | 0.459 | 33 | 0.491 | 0.214 | 1.39 | OK |
| centernet_reid | **0.338** | 0.256 | 0.454 | 0.303 | 0.430 | 27 | 0.464 | 0.212 | 1.35 | OK |
| v26_reid | **0.336** | 0.284 | 0.402 | 0.334 | 0.417 | 58 | 0.583 | 0.088 | 1.39 | OK |
| v1_reid | **0.329** | 0.304 | 0.360 | 0.364 | 0.430 | 138 | 0.452 | 0.207 | 1.44 | OK |
| ssd_reid | **0.282** | 0.237 | 0.411 | 0.276 | 0.345 | 32 | 0.538 | 0.025 | 1.34 | OK |

Latency in this table: RTX 4090 server (CPU tracker time for tracking-by-detection); the v1.0 tables use an RTX 4070
Laptop GPU, so compare ms values only within one machine.

## Verification history

| date | code | step |
| --- | --- | --- |
| 2026-12-09 | v12_06 | ported after the official code; `tools/mot/check_port.py` (official tracker class vs port, random detection streams): ids and boxes identical frame by frame (camera motion excluded, see deviations) |
| 2026-12-10 | v12_09 | lost-track bookkeeping and exact Cholesky Kalman update as the official code |
| 2026-12-10 | v12_18 | full results in `results/` (26 run(s)), causality check OK on every run |

Deviations from the official code: camera motion: the compiled OpenCV videostab estimator has no Python binding; rebuilt with cv2.estimateAffinePartial2D (close, not bit-identical).

## Precise verification (to do when the budget allows)

This repository was published after a minimal check. The full protocol of the MOT series:

```bash
MODE=full bash jobs/run_min.sh sparsetrack          # all 26 detector runs (v1.0 protocol), CPU only
python tools/mot/run_tracker.py --source kittimots --dets dets/<det>.npz --trackers sparsetrack --score-thr 0.5
python tools/mot/check_port.py sparsetrack --official <official clone> --seqs 100 --frames 300
```

Cost: CPU job (tracker only): about 6-12 h on 1 core for 26 detectors; a GPU (H100 or other) is not needed. Latency for the v1.0 tables: re-time on the RTX 4070 Laptop GPU reference machine.
After the full run, rebuild this repository with `tools/mot/build_repo_v12.py` (the README switches to
"full verification" automatically when the full results are present).

## Protocol (all MOT_* repositories)

- Online / causal only: the output of frame t must not change when later frames are removed (checked on every run).
- Detectors (tracking-by-detection): 1216 x 384 input, trained from scratch on KITTI-MOTS train (12 sequences),
  30 epochs, Adam 1e-4, effective batch 8, seed 777 (*Physical AI Object Detection* series).
- Metrics: HOTA / DetA / AssA (TrackEval pinned at 12c8791, car / pedestrian mean), MOTA, IDF1, IDSW.
- Official default parameters; frame-based values given for 30 fps are scaled to 10 fps (`[Unified]`).

## Data: KITTI-MOTS (box level, val = 9 sequences, 2,981 frames)

KITTI tracking images (21 training sequences) with instance / track annotations; boxes = tight boxes of the masks,
classes car and pedestrian, ignore regions (id 10000) neither rewarded nor penalised. The annotations are taken from
the **KITTI-STEP** panoptic maps (same sequences and split, car / person instances merged from KITTI-MOTS; frames,
track counts and pedestrian masks match the KITTI-MOTS paper, car masks differ by 39 of 26,899).

```bash
bash tools/mot/get_kitti_mots.sh            # KITTI tracking images + annotations (KITTI-STEP fallback)
python tools/mot/kittimots_to_voc.py        # VOC-layout copy with tracks + count report
UNIFIED_IMAGE_DATASET=kittimots python tools/mot/count_loader.py     # counts as the loaders read them
```

**Licence of the data and of every trained weight here: KITTI / KITTI-MOTS / KITTI-STEP are CC BY-NC-SA 3.0
(non-commercial).**

## Usage

```bash
pip install -r requirements.txt
pip install "git+https://github.com/JonathonLuiten/TrackEval.git@12c8791b303e0a0b50f753af204249e622d0281a"
python tools/mot/run_tracker.py --source kittimots --dets dets/cascade_rcnn_reid.npz --trackers sparsetrack --causal
# detections (+ ReID features): Release of Statera-Workshop/MOT_Detectors_KITTIMOTS -> dets/
bash jobs/run_min.sh sparsetrack           # the minimal verification of this repository
```

`jobs/*.sh` are the server scripts of the runs (comments in Korean; paths below `$MOT_ROOT`).

## Files

```
common/mot/               trackers (trackers.py v1.0, trackers_v12.py v1.2), core, evaluation, ReID
tools/mot/run_tracker.py  run / time / evaluate trackers on saved detections (+ causality check)
tools/mot/check_port.py
jobs/run_min.sh
results/                  evaluation JSON of this repository
THIRD_PARTY.md            sources and licences
```

## Global Collaboration

Hills Robotics is currently participating in multiple projects in Korea and internationally.

We are actively interested in building relationships with organizations that can complement our technology with global sales networks, distribution channels, system integration capabilities, manufacturing ecosystems, AI infrastructure, robotics technologies, research capabilities, or strategic investment.

Several technology and business collaborations are already underway. Some partners, projects, system architectures, and commercial programs cannot be publicly disclosed because they are subject to confidentiality and business agreements.

We believe that the emerging Physical AI ecosystem cannot be built by a single company.
It requires a global network connecting robotics companies, AI researchers, semiconductor and computing companies, sensor manufacturers, software developers, universities, system integrators, industrial customers, investors, and global distribution partners.

We have now begun our serious exploration of the Physical AI frontier, and we welcome connections with people and organizations who want to build this ecosystem together.

## Research, Contribution, and Donation

The repositories of the Statera Working Group are intended to contribute to the broader technical discussion around Physical AI.

Researchers, engineers, developers, companies, universities, and independent contributors interested in these subjects are welcome to connect with us.

If you would like to collaborate on Physical AI or autonomous robotics, participate in research or technology development, discuss international business cooperation, propose technology or platform integration, contribute technical knowledge, or support this GitHub knowledge initiative through sponsorship or donation, please contact us.

## Contact

**Richard Minsoo Go**
Head of AI, Hills Robotics
Statera Working Group

Personal / Research Contact:
[gominsoo888@gmail.com](mailto:gominsoo888@gmail.com)

Hills Robotics / Business Contact:
[minsoo.go@hillslogis.com](mailto:minsoo.go@hillslogis.com)

Hills Robotics:
https://hillslogis.com/

For inquiries regarding next-generation outdoor autonomous robotic platforms, Physical AI Spider Grid, Intelligence Cabinet, Edge AI, or On-Premise AI architectures that are not yet publicly presented on the company website, please contact us directly.

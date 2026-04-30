# Paimon Dynamic Tracking and Localization System

An engineering-focused computer vision project for single-target detection, tracking, and center localization built on YOLOv8 and ByteTrack.

## Project Highlights

- ByteTrack-based online tracking: `persist=True` is enabled in the demo pipeline and explicitly mounts `bytetrack.yaml` for cross-frame identity continuity.
- Center localization and trajectory visualization: each tracked bounding box is converted into `(center_x, center_y)` and rendered together with a bounded trajectory buffer to avoid unbounded memory growth.
- Active learning style data loop: the repository includes frame extraction, auto-labeling, label inspection, hard-case mining, filtered dataset rebuild, and re-training scripts.
- Temporal smoothing compensation: `run_demo_pro.py` applies exponential moving average smoothing to track centers, reducing jitter in video demos.

## Current Repository Status

The original workspace at `C:\code` is still an experimental workbench and is not yet a clean release root. It mixes together:

- source scripts
- datasets
- training artifacts
- pretrained and finetuned weights
- input videos and output demos

To generate a cleaner delivery structure, run:

```bash
python organize_release.py --target "D:\Pamion_Version_Project"
```

## Recommended Release Layout

```text
Pamion_Version_Project/
  README.md
  requirements.txt
  src/
  datasets/
  weights/
  assets/
    inputs/
    outputs/
  artifacts/
```

## Core Scripts

- `run_demo_pro.py`: production-oriented tracking demo with ByteTrack, center localization, bounded track history, temporal smoothing, and failure guards.
- `run_demo.py`: legacy visualization demo.
- `predict.py`: direct tracking inference on a full video source.
- `extract_frames.py`: frame extraction from raw videos.
- `auto_label.py`: pseudo-label generation for the next training round.
- `check_labels.py`: manual visualization of generated labels.
- `mine_hard_cases.py`: low-confidence and missed-detection sample mining.
- `build_v2_dataset.py`: filtered dataset rebuild from cleaned labels.
- `split_dataset.py`: train/validation split creation.
- `train.py`, `train_v2.py`, `train_v3.py`: detector training entry points.

## Audit Notes

- Hard Mining is supported by `mine_hard_cases.py`.
- The active learning loop is partially scripted rather than fully automated as one orchestration pipeline, but the required stages do exist in the repository.
- Spatial-temporal smoothing now exists in `run_demo_pro.py`; before this patch it was not implemented in code.
- `lapx` is explicitly pinned in `requirements.txt` to reduce ByteTrack environment issues on clean machines.

## Reproducibility

1. Create a Python environment.
2. Install dependencies with `pip install -r requirements.txt`.
3. Prepare weights under `runs/detect/.../best.pt` or point `run_demo_pro.py` to a custom weights path.
4. Run the tracking demo:

```bash
python run_demo_pro.py --source input.mp4 --output outputs/demo_presentation.mp4
```

## Engineering Recommendation

Before final external delivery, use the generated reorganization script to export the project into a clean release directory and exclude transient training caches such as `runs/` visualizations unless they are intentionally part of the handoff package.

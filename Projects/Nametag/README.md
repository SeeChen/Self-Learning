<div align="center">

# Nametag

**Staff detection with YOLOv8**

[Summary](#1-summary) · [Environment](#2-environment-setup) · [Dataset](#3-dataset-setup) · [Training](#4-model-training) · [Results](#5-result) · [Limitations](#limitations) · [Run locally](#6-running-the-training-process)

</div>

## 1. Summary

Can a small detector tell when a staff member wearing a nametag appears in an overhead video? I used YOLOv8n to locate staff in individual frames. The [original clip](./data/raw/sample.mp4) and [annotated video](./results/result.mp4) show the same 53.64 seconds at 25 frames per second.

The green rectangles show predictions for class 0 (`staff`). The detector does not read names or maintain a person's identity across frames. The demo shows where the model placed boxes on the source footage.

**How well would it work on a new video?** That remains open. In the archived v3 split, 66 of 115 validation images also appear in training. The [recorded metrics](#5-result) describe these runs, and the [dataset audit](#limitations) explains why they cannot establish performance on unseen footage.

## 2. Environment Setup

The original setup used Windows 11, Conda, 16 GB of RAM and an NVIDIA RTX 3050. The notes list CUDA 12.6. The [package export](./requirements.txt) records Python 3.11.10, PyTorch 2.4.1+cu124, OpenCV 4.10.0.84 and Ultralytics 8.3.10.

For a fresh environment, review [environment.yml](./environment.yml) and adapt any machine-specific paths and GPU packages before creating it. The `requirements.txt` file contains Conda build identifiers and pip-installed packages. Treat it as an environment record, not a portable `pip install -r` file. A clean installation and full retraining have not been verified after the directory changes.

## 3. Dataset Setup

The [dataset configuration](./configs/data.yaml) maps class IDs to `0 staff`, `1 person` and `2 nametag`. Each annotation row contains a class ID followed by normalized box center coordinates, width and height.

| Location | Contents |
| --- | --- |
| [data/raw](./data/raw/) and [data/frames](./data/frames/) | Source video and 1,341 extracted frames |
| [data/dataset](./data/dataset/) | Working copy with [training](./data/dataset/train/) and [validation](./data/dataset/valid/) images and labels |
| [tools/labelImg](./tools/labelImg/) | Historical annotation tool and class lists |
| [experiments](./experiments/) | Dataset snapshots, run arguments, logs, charts and weights for each version |
| [models](./models/) | Standalone copies of the three selected PyTorch checkpoints |
| [results](./results/) | Recorded video output |

The working images and labels match the [v3 snapshot](./experiments/v3/dataset/). The working copy also contains two label caches. The original notes mention 1,370 frames and 370 initial selections. The archive contains 1,341 extracted frames and 371 v1 image files. The tables below use the archived counts. The reason for the discrepancy is unknown.

## 4. Model Training

I started with manual annotations, ran the detector on video frames, and reviewed both correct detections and mistakes to refine the labels. The next round used a sample of 100 images. The [v2 arguments](./experiments/v2/runs/detect/train_model/args.yaml) show that training continued from v1 weights. For v3, I returned to the YOLOv8n base checkpoint with the expanded dataset.

All three runs used 640-pixel inputs, a maximum of 1,000 epochs, patience of 100 and training seed 0. The saved arguments describe the original runs. Their paths may refer to the earlier directory layout.

| Run and arguments | Initial weights | Batch | Train files | Validation files | Epochs logged |
| --- | --- | ---: | ---: | ---: | ---: |
| [v1](./experiments/v1/runs/detect/train_model/args.yaml) | `yolov8n.pt` | 32 | 296 | 75 | 730 |
| [v2](./experiments/v2/runs/detect/train_model/args.yaml) | `best_v1.pt` | 32 | 80 | 20 | 516 |
| [v3](./experiments/v3/runs/detect/train_model/args.yaml) | `yolov8n.pt` | 8 | 456 | 115 | 708 |

## 5. Result

### Recorded validation metrics

Each link opens the original CSV. **Peak** selects the row with the highest `metrics/mAP50-95(B)` within that run. Precision, recall and mAP50 come from that same row. **Final** is the last logged epoch. All values are the original fractions on a 0–1 scale.

| Run | Row | Epoch | Precision | Recall | mAP50 | mAP50–95 |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| [v1](./experiments/v1/runs/detect/train_model/results.csv) | Peak | 630 | 0.95265 | 0.95746 | 0.97401 | 0.75836 |
| v1 | Final | 730 | 0.96158 | 0.92520 | 0.98178 | 0.74311 |
| [v2](./experiments/v2/runs/detect/train_model/results.csv) | Peak | 416 | 0.98771 | 0.99849 | 0.99459 | 0.89462 |
| v2 | Final | 516 | 0.97727 | 0.99689 | 0.99414 | 0.88191 |
| [v3](./experiments/v3/runs/detect/train_model/results.csv) | Peak | 608 | 0.93985 | 0.98298 | 0.97535 | 0.80830 |
| v3 | Final | 708 | 0.94320 | 0.98389 | 0.96890 | 0.78181 |

These are aggregate detection metrics. They do not give the fraction of frames in which the model correctly answered “Is staff present?” The peak row is a way to summarize the CSV. It does not identify the exact epoch stored in `best.pt`.

### Limitations

The audit compared Git blob IDs to find byte-identical images and matched those IDs to [original frame numbers](./data/frames/). Each overlap column counts validation files with at least one qualifying training image in the same version. The columns can overlap. Box counts cover both splits and include repeated images.

| Snapshot | Exact match in train | Adjacent frame in train | Staff boxes | Person boxes | Nametag boxes |
| --- | ---: | ---: | ---: | ---: | ---: |
| [v1](./experiments/v1/dataset/) | 6 / 75 | 71 / 75 | 207 | 1,022 | 207 |
| [v2](./experiments/v2/dataset/) | 0 / 20 | 20 / 20 | 0 | 1,550 | 0 |
| [v3](./experiments/v3/dataset/) | 66 / 115 | 113 / 115 | 226 | 9,430 | 226 |

- **Data leakage.** The 571 v3 files represent 361 distinct image contents. Training already included 57.4% of the validation files by content. Even adjacent frames can show almost the same scene. This can inflate scores. The logs cannot tell us by how much.
- **Annotation differences.** For 33 v3 validation files, a matching training image has a different number of boxes. For example, [training labels](./experiments/v3/dataset/train/labels/frame_0006.txt) contain 16 boxes and [validation labels](./experiments/v3/dataset/valid/labels/0176.txt) contain 17 for identical pixels. The counts alone cannot establish which annotation is correct.
- **Different class coverage.** The archived v2 labels contain only `person` boxes. Its high score provides no direct evidence for staff or nametag detection. In v3, `person` accounts for 9,430 of 9,882 boxes (95.4%). A fair comparison needs a common evaluation set and separate results for each class.
- **Reproducibility.** The split helper shuffles files without a fixed seed. The training seed does not reproduce that earlier shuffle. The archive preserves the splits, but it cannot establish that every file was identical at training time.

To test generalization, I would first reserve an independent recording, keep repeated and nearby frames together, and review conflicting annotations. I would then measure staff presence per frame and box localization separately. No such held-out result is included here.

### Inspect the original artifacts

| Question | Evidence from v3 |
| --- | --- |
| How did losses and validation metrics change? | [Training curves](./experiments/v3/runs/detect/train_model/results.png) · [Epoch log](./experiments/v3/runs/detect/train_model/results.csv) |
| How does confidence affect detections? | [F1](./experiments/v3/runs/detect/train_model/F1_curve.png) · [Precision](./experiments/v3/runs/detect/train_model/P_curve.png) · [Recall](./experiments/v3/runs/detect/train_model/R_curve.png) · [Precision–recall](./experiments/v3/runs/detect/train_model/PR_curve.png) |
| Which classes were confused? | [Counts](./experiments/v3/runs/detect/train_model/confusion_matrix.png) · [Normalized matrix](./experiments/v3/runs/detect/train_model/confusion_matrix_normalized.png) |
| How are the labels distributed? | [Label plots](./experiments/v3/runs/detect/train_model/labels.jpg) · [Box correlations](./experiments/v3/runs/detect/train_model/labels_correlogram.jpg) |
| What went into training? | [Batch 0](./experiments/v3/runs/detect/train_model/train_batch0.jpg) · [Batch 1](./experiments/v3/runs/detect/train_model/train_batch1.jpg) · [Batch 2](./experiments/v3/runs/detect/train_model/train_batch2.jpg) |
| How do predictions compare with annotations? | [Validation labels](./experiments/v3/runs/detect/train_model/val_batch0_labels.jpg) · [Predictions on the same batch](./experiments/v3/runs/detect/train_model/val_batch0_pred.jpg) |

Open [v1](./experiments/v1/), [v2](./experiments/v2/) or [v3](./experiments/v3/) and follow `runs/detect/train_model/` to inspect the original artifacts. The [v3 weights](./experiments/v3/runs/detect/train_model/weights/) include the [selected checkpoint](./experiments/v3/runs/detect/train_model/weights/best.pt), [last checkpoint](./experiments/v3/runs/detect/train_model/weights/last.pt) and [ONNX export](./experiments/v3/runs/detect/train_model/weights/best.onnx).

## 6. Running the Training Process

### Run the recorded example locally

Start in `Projects/Nametag/` with the dependencies installed, an interactive display and a checkout that includes the [sample video](./data/raw/sample.mp4) and [v3 weights](./models/best_v3.pt). Review the source and use only checkpoints you trust. [Code.py](./src/Code.py) runs no tasks by default.

```bash
python -c "from src.Code import detect_video; detect_video()"
```

Look for green staff boxes in the preview. Press `q` to stop early. Each run writes to `output/video-*/result.mp4`, leaving [the archived result](./results/result.mp4) intact. The preview requires OpenCV GUI support.

### Start a new training run

Use a disposable working copy if you need to preserve local label caches. Training requires the full working dataset and access to the base `yolov8n.pt` weights. The following command starts a new run with the current v3-style settings and can take up to 1,000 epochs.

```bash
python -c "from src.Code import train; train()"
```

Training writes under `output/` and requests an ONNX export. To investigate an earlier run, compare its saved arguments and dataset snapshot with the current configuration before changing anything.

The remaining helpers are optional. `detect_all_frame()` writes predicted labels under `output/frames-*/`. `devide_data()` expects locally supplied `mark/images/` and `mark/labels/` and writes a new split under `output/split-*/`. It does not replace the working dataset. `check_model()` only loads the v1 checkpoint.

## Licensing and data provenance

[Ultralytics 8.3.10](https://pypi.org/project/ultralytics/8.3.10/) lists [AGPL-3.0](https://github.com/ultralytics/ultralytics/blob/v8.3.10/LICENSE). Review the [Ultralytics model terms](https://www.ultralytics.com/license) before reuse. The source footage came from a third party. Check permissions separately before redistributing it, derived frames or previews. The repository's MIT notice alone does not establish permission to redistribute those materials.

---
<div align="right">

###### *Original experiment by [SeeChen](https://github.com/SeeChen/) · October 2024*
</div>

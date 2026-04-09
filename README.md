# TrafficSignal-AD Dataset

This repository hosts **TrafficSignal-AD**, a dataset for traffic signal anomaly detection with hierarchical annotations for both signal groups and individual indications.

A **small public subset** is now included in this repository for format inspection, sample experiments, and reproducibility checks. The **full dataset** will be released after the associated paper is accepted for publication.

## Released Subset

The current public subset contains:

- 20 images in `dataset/images/`
- 20 label files in `dataset/labels/`
- 96 annotated objects in YOLO text format
- 9 class definitions listed in `dataset/data.yaml`

The released files are intended as a preview of the dataset structure and annotation style. The subset may not cover every class evenly.

## Repository Structure

```text
.
├── dataset
│   ├── data.yaml
│   ├── images
│   └── labels
└── image
    └── README
```

Each image in `dataset/images/` has a label file with the same base name in `dataset/labels/`.

## Annotation Format

Labels follow the standard YOLO bounding-box format:

```text
<class_id> <x_center> <y_center> <width> <height>
```

All coordinates are normalized to the image width and height.

The class mapping in `dataset/data.yaml` is:

| ID | Class |
| --- | --- |
| 0 | `normal_signal` |
| 1 | `multi_signal` |
| 2 | `abnormal_signal` |
| 3 | `left` |
| 4 | `straight` |
| 5 | `right` |
| 6 | `uturn` |
| 7 | `circle` |
| 8 | `other` |

These labels preserve the hierarchical annotation idea of the full dataset by combining signal-level categories and indication-level categories.

## Data Annotation Rules

![Data Annotation Rules](image/README/1763030132706.png)

## Example Detection Result

The figure below shows an example detection result for traffic signal anomaly analysis.

![Example Detection Result](image/README/1763030310747.png)

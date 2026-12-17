# Oral Cyst Radiograph Dataset (`Oral-Cyst-Dataset`)

## Overview

This repository provides a **publicly available, de-identified subset** of an **Oral Cyst Dataset** consisting of dental panoramic radiographs across two distinct jaw/oral cyst categories:

- **Dentigerous Cyst** (`images/dentigerous_cyst/`)
- **Radicular Cyst** (`images/radicular_cyst/`)

The complete oral cyst dataset comprises **300 radiographic images in total**. This public release shares **154 de-identified oral radiographic images** for open academic research and reproducibility. All diagnostic/pathology reports and personal identifiers have been strictly excluded, and all released image files have been sequentially renamed.

## Dataset Summary

| Category | Directory | Publicly Released Images | Image Formats | Naming Pattern |
|---|---|---:|---|---|
| Dentigerous Cyst | `images/dentigerous_cyst/` | 72 | `.jpg` (72) | `dentigerous_cyst_001.jpg` – `dentigerous_cyst_072.jpg` |
| Radicular Cyst | `images/radicular_cyst/` | 82 | `.jpg` (77), `.png` (5) | `radicular_cyst_001.png` – `radicular_cyst_082.jpg` |
| **Total (Public Subset)** | `images/` | **154** | **`.jpg` (149), `.png` (5)** | Sequential numbering per class |

> **Full Dataset Size:** 300 oral cyst radiographic images in total (154 publicly released in this repository; 146 remaining images available upon request).

## Directory Structure

```text
Oral-Cyst-Dataset/
├── README.md
└── images/
    ├── dentigerous_cyst/
    │   ├── dentigerous_cyst_001.jpg
    │   ├── ...
    │   └── dentigerous_cyst_072.jpg
    └── radicular_cyst/
        ├── radicular_cyst_001.png
        ├── ...
        └── radicular_cyst_082.jpg
```

## De-identification & Content Scope

- **Oral radiographs only:** Only oral radiographic images are included in this repository. No clinical notes, pathology reports, or diagnostic documents are included.
- **De-identified filenames:** Original folder names and file names have been completely removed and replaced with sequential class-based identifiers.
- **Metadata check:** Released image files have been verified to contain no text-based EXIF personal metadata.

## Access to the Remaining Data

This repository contains the publicly released de-identified portion of the **300-image** oral cyst dataset.

To request access to the remaining images of the complete dataset for academic or research purposes, please contact:

- **Email:** [ilsebillbozdemir67@gmail.com](mailto:ilsebillbozdemir67@gmail.com)

## Usage Notice

This dataset is shared for non-commercial academic research and educational purposes. Please ensure appropriate institutional ethics compliance when using clinical imaging datasets in downstream studies.

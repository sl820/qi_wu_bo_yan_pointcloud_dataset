# Qi Wu Bo Yan Cultural Relic 3D Point Cloud Dataset

![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-blue.svg)

A high-quality 3D point cloud dataset containing **41 Chinese ancient cultural relics**, suitable for point cloud quality assessment, 3D reconstruction, and computer graphics research.

## Dataset Preview

### Sample Point Cloud Visualization

![Golden Ge Zun Preview](images/Golden_Ge_Zun_preview.png)

*Golden Ge Zun (金戈尊) - 50,000 points with normals*

### Quality Level Comparison

![Quality Comparison](images/Golden_Ge_Zun_quality_comparison.png)

*Same artifact at different quality levels: LQ (1,000 pts) → MQ (10,000 pts) → HQ (50,000 pts)*

### Dataset Gallery

![Dataset Gallery](images/dataset_gallery.png)

## Repository Structure

```
qi_wu_bo_yan_pointcloud_dataset/
├── images/             # Point cloud visualizations
│   ├── Golden_Ge_Zun_preview.png
│   ├── Golden_Ge_Zun_quality_comparison.png
│   ├── dataset_gallery.png
│   └── ...
├── data/               # Point cloud data files
│   ├── 金戈尊_HQ.ply
│   └── ...
├── README.md
├── README_en.md
├── LICENSE
└── metadata_full.csv
```

## Dataset Overview

| Attribute | Value |
|-----------|-------|
| Number of Relics | 41 |
| Data Size | ~98 MB |
| Formats | PLY, LAS, XYZ |
| Quality Levels | LQ (1K) / MQ (10K) / HQ (50K) |

## Formats

| Format | Suffix | Points | Description |
|--------|--------|--------|-------------|
| PLY (normals) | `*_normals.ply` | 50,000 | x/y/z/nx/ny/nz, LPIPS-compatible |
| PLY HQ | `*_HQ.ply` | 50,000 | Full density |
| PLY MQ | `*_MQ.ply` | 10,000 | Medium density |
| PLY LQ | `*_LQ.ply` | 1,000 | Low density |
| LAS | `*.las` | Variable | CloudCompare compatible |
| XYZ | `*.xyz` | Variable | Plain text |

## Relic Categories

| Category | Count | Examples |
|----------|-------|----------|
| Bronzes | 24 | Golden Ge Zun, Fifteen-Lamp Bronze Cauldron |
| Porcelains | 8 | White-Glazed Lamp, Sui Dynasty Ewer |
| Jades | 2 | Jade Candleholder, Gold Tiger Ornament |
| Pottery | 7 | Painted Lion Lamp, Fossil Horse |

## Citation

```bibtex
@dataset{qi_wu_bo_yan_pointcloud,
  title = {Qi Wu Bo Yan Cultural Relic 3D Point Cloud Dataset},
  author = {sl820},
  year = {2026},
  url = {https://github.com/sl820/qi_wu_bo_yan_pointcloud_dataset}
}
```

## License

CC BY-SA 4.0 - See [LICENSE](LICENSE) for details.

# Qi Wu Bo Yan Cultural Relic 3D Point Cloud Dataset

![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-blue.svg)

A high-quality 3D point cloud dataset containing **41 Chinese ancient cultural relics**, suitable for point cloud quality assessment, 3D reconstruction, and computer graphics research.

## Dataset Overview

| Attribute | Value |
|-----------|-------|
| Number of Relics | 41 |
| Data Size | ~98 MB |
| Formats | PLY, LAS, XYZ |
| Quality Levels | LQ (1K) / MQ (10K) / HQ (50K) |

## Formats

| Format | Points | Description |
|--------|--------|-------------|
| PLY (normals) | 50,000 | x/y/z/nx/ny/nz, LPIPS-compatible |
| PLY HQ | 50,000 | High quality |
| PLY MQ | 10,000 | Medium quality |
| PLY LQ | 1,000 | Low quality |
| LAS | Variable | CloudCompare compatible |
| XYZ | Variable | Plain text |

## Citation

```
@dataset{qi_wu_bo_yan_pointcloud,
  title = {Qi Wu Bo Yan Cultural Relic 3D Point Cloud Dataset},
  author = {sl820},
  year = {2026},
  url = {https://github.com/sl820/qi_wu_bo_yan_pointcloud_dataset}
}
```

## License

CC BY-SA 4.0 - See [LICENSE](LICENSE) file for details.

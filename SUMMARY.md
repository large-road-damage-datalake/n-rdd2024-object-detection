# Summary

- Dataset package: N-RDD2024
- Source dataset: Mendeley Data
- Task: object_detection
- Image count: 24020
- Annotation count: 55546
- Class setup: 10 (D00, D10, D20, D30, D40, D50, D60, D70, D80, D90)
- Annotation formats available in source: VOC, COCO, YOLO
- Image provenance: reused from RDD2022 with refined annotations

Primary reference:
- DOI: 10.17632/27c8pwsd6v.5

## Notes

- 23,927 of the 24,020 images are copies of RDD2022 images: the 5,025 test images are byte-identical, and 18,902 training and validation images are re-encoded copies. LRDDB image totals count them under RDD2022, so this package adds 93 unique images, near-blank frames that could not be matched reliably.

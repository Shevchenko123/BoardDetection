# SAM ViT-B prompted experiment

## Summary
- Model: facebookresearch/segment-anything `vit_b`
- Checkpoint: `models_sam\sam_vit_b_01ec64.pth`
- Photos processed: 92
- SAM input max side: 1024px
- Average IoU: 0.9260
- Median IoU: 0.9352
- Average mean deviation px: 18.57
- Status good / needs review / bad: 81 / 11 / 0

## Important limitation
This is prompted SAM inference, not SAM training. Prompts are derived from manual polygons: bbox + positive and negative points.
For evaluation, the best of SAM's 3 multimask outputs is selected by IoU against manual ground truth.
In production without ground truth this oracle selection is not available.

I don't have enough information to confidently assess this: SAM's performance on new unannotated photos without manual prompts was not tested here.

## Worst photos
- IMG_6707.jpg: IoU=0.8446, mean=31.34 px, status=needs review
- IMG_6720.jpg: IoU=0.8527, mean=28.72 px, status=needs review
- IMG_6717.jpg: IoU=0.8558, mean=28.39 px, status=needs review
- IMG_6672.jpg: IoU=0.8593, mean=28.45 px, status=needs review
- IMG_6727.jpg: IoU=0.8632, mean=31.36 px, status=needs review
- IMG_6715.jpg: IoU=0.8653, mean=30.95 px, status=needs review
- IMG_6686.jpg: IoU=0.8690, mean=23.34 px, status=needs review
- IMG_6724.jpg: IoU=0.8734, mean=30.76 px, status=needs review
- IMG_6690.jpg: IoU=0.8756, mean=31.85 px, status=needs review
- IMG_6680.jpg: IoU=0.8757, mean=24.27 px, status=needs review

| Photo | Mean px | Max px | IoU | Status |
|---|---:|---:|---:|---|
| IMG_6636.jpg | 7.81 | 32.33 | 0.9762 | good |
| IMG_6637.jpg | 14.91 | 83.88 | 0.9497 | good |
| IMG_6638.jpg | 9.78 | 43.34 | 0.9606 | good |
| IMG_6639.jpg | 10.68 | 46.49 | 0.9617 | good |
| IMG_6640.jpg | 13.32 | 40.98 | 0.9531 | good |
| IMG_6641.jpg | 19.91 | 74.84 | 0.9322 | good |
| IMG_6642.jpg | 24.02 | 72.06 | 0.9043 | good |
| IMG_6643.jpg | 15.45 | 48.56 | 0.9479 | good |
| IMG_6644.jpg | 14.13 | 34.87 | 0.9442 | good |
| IMG_6645.jpg | 18.42 | 48.50 | 0.9442 | good |
| IMG_6646.jpg | 16.59 | 61.39 | 0.9379 | good |
| IMG_6647.jpg | 19.56 | 85.33 | 0.9223 | good |
| IMG_6648.jpg | 14.10 | 40.75 | 0.9480 | good |
| IMG_6649.jpg | 13.88 | 42.99 | 0.9511 | good |
| IMG_6650.jpg | 15.92 | 35.68 | 0.9454 | good |
| IMG_6651.jpg | 8.66 | 57.15 | 0.9743 | good |
| IMG_6652.jpg | 24.95 | 65.07 | 0.9138 | good |
| IMG_6653.jpg | 10.80 | 32.46 | 0.9614 | good |
| IMG_6654.jpg | 15.30 | 36.05 | 0.9440 | good |
| IMG_6655.jpg | 14.25 | 58.76 | 0.9524 | good |
| IMG_6656.jpg | 21.23 | 58.18 | 0.9285 | good |
| IMG_6657.jpg | 16.62 | 74.45 | 0.9417 | good |
| IMG_6658.jpg | 16.76 | 61.70 | 0.9529 | good |
| IMG_6659.jpg | 23.41 | 54.47 | 0.9315 | good |
| IMG_6660.jpg | 17.26 | 57.27 | 0.9425 | good |
| IMG_6661.jpg | 24.46 | 77.57 | 0.9076 | good |
| IMG_6662.jpg | 17.14 | 47.63 | 0.9356 | good |
| IMG_6663.jpg | 15.17 | 54.39 | 0.9446 | good |
| IMG_6664.jpg | 7.81 | 36.81 | 0.9719 | good |
| IMG_6665.jpg | 9.39 | 40.17 | 0.9752 | good |
| IMG_6666.jpg | 11.55 | 60.40 | 0.9643 | good |
| IMG_6667.jpg | 31.21 | 94.03 | 0.8789 | needs review |
| IMG_6668.jpg | 16.07 | 56.68 | 0.9410 | good |
| IMG_6669.jpg | 17.99 | 68.81 | 0.9015 | good |
| IMG_6670.jpg | 29.39 | 74.19 | 0.8822 | good |
| IMG_6671.jpg | 16.13 | 45.01 | 0.9353 | good |
| IMG_6672.jpg | 28.45 | 80.80 | 0.8593 | needs review |
| IMG_6673.jpg | 16.03 | 55.12 | 0.9443 | good |
| IMG_6674.jpg | 18.43 | 60.53 | 0.9285 | good |
| IMG_6675.jpg | 24.50 | 115.10 | 0.8960 | good |
| IMG_6676.jpg | 17.36 | 68.67 | 0.9224 | good |
| IMG_6678.jpg | 10.87 | 38.69 | 0.9614 | good |
| IMG_6679.jpg | 15.18 | 43.46 | 0.9436 | good |
| IMG_6680.jpg | 24.27 | 106.73 | 0.8757 | needs review |
| IMG_6681.jpg | 18.36 | 91.33 | 0.9283 | good |
| IMG_6682.jpg | 13.93 | 31.91 | 0.9509 | good |
| IMG_6683.jpg | 18.55 | 78.50 | 0.9128 | good |
| IMG_6684.jpg | 17.17 | 47.35 | 0.9485 | good |
| IMG_6685.jpg | 22.42 | 89.45 | 0.9120 | good |
| IMG_6686.jpg | 23.34 | 81.79 | 0.8690 | needs review |
| IMG_6687.jpg | 14.55 | 45.10 | 0.9462 | good |
| IMG_6688.jpg | 19.91 | 84.88 | 0.9091 | good |
| IMG_6689.jpg | 24.25 | 68.71 | 0.8872 | good |
| IMG_6690.jpg | 31.85 | 78.17 | 0.8756 | needs review |
| IMG_6691.jpg | 16.53 | 71.85 | 0.9338 | good |
| IMG_6692.jpg | 19.21 | 79.54 | 0.9307 | good |
| IMG_6693.jpg | 14.25 | 102.07 | 0.9461 | good |
| IMG_6694.jpg | 12.99 | 50.71 | 0.9413 | good |
| IMG_6695.jpg | 24.08 | 64.53 | 0.8855 | good |
| IMG_6696.jpg | 16.53 | 45.96 | 0.9351 | good |
| IMG_6697.jpg | 21.52 | 61.82 | 0.8909 | good |
| IMG_6698.jpg | 19.20 | 78.76 | 0.9181 | good |
| IMG_6699.jpg | 18.77 | 44.58 | 0.9263 | good |
| IMG_6700.jpg | 21.17 | 104.40 | 0.9091 | good |
| IMG_6701.jpg | 7.57 | 28.11 | 0.9722 | good |
| IMG_6702.jpg | 26.76 | 70.36 | 0.8888 | good |
| IMG_6703.jpg | 10.90 | 46.86 | 0.9607 | good |
| IMG_6704.jpg | 22.70 | 94.27 | 0.9079 | good |
| IMG_6705.jpg | 13.40 | 60.23 | 0.9507 | good |
| IMG_6706.jpg | 20.33 | 94.36 | 0.9369 | good |
| IMG_6707.jpg | 31.34 | 112.37 | 0.8446 | needs review |
| IMG_6708.jpg | 20.30 | 71.76 | 0.9080 | good |
| IMG_6709.jpg | 21.43 | 57.45 | 0.9103 | good |
| IMG_6710.jpg | 11.40 | 33.82 | 0.9507 | good |
| IMG_6711.jpg | 11.35 | 31.59 | 0.9485 | good |
| IMG_6712.jpg | 20.35 | 68.30 | 0.8900 | good |
| IMG_6713.jpg | 26.62 | 81.67 | 0.9221 | good |
| IMG_6714.jpg | 26.13 | 65.30 | 0.8990 | good |
| IMG_6715.jpg | 30.95 | 100.73 | 0.8653 | needs review |
| IMG_6716.jpg | 11.04 | 38.88 | 0.9634 | good |
| IMG_6717.jpg | 28.39 | 115.56 | 0.8558 | needs review |
| IMG_6718.jpg | 12.60 | 33.69 | 0.9578 | good |
| IMG_6719.jpg | 17.20 | 59.98 | 0.9241 | good |
| IMG_6720.jpg | 28.72 | 100.14 | 0.8527 | needs review |
| IMG_6721.jpg | 13.89 | 51.92 | 0.9564 | good |
| IMG_6722.jpg | 17.36 | 77.40 | 0.9254 | good |
| IMG_6723.jpg | 16.76 | 56.37 | 0.9379 | good |
| IMG_6724.jpg | 30.76 | 96.05 | 0.8734 | needs review |
| IMG_6725.jpg | 15.26 | 45.64 | 0.9364 | good |
| IMG_6726.jpg | 14.14 | 51.55 | 0.9440 | good |
| IMG_6727.jpg | 31.36 | 101.85 | 0.8632 | needs review |
| IMG_6728.jpg | 31.32 | 92.11 | 0.9019 | good |

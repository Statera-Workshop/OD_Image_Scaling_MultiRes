# OD_Image_Scaling_MultiRes

**Phase 2 item `DynamicModelScaling` - S-verification (works + converges on simple data) on FashionLetters36**

Part of the Physical AI Spider Grid (PAI-SG) Phase 2 series of the Statera Working Group. This repository is at the **S level**: one setting, no tuning, seed 777 (other seeds where listed). It shows that the method runs and converges on the controlled data named above; it is not a benchmark, and differences smaller than the seed spread below are not evidence. The detailed verification (D) is added later.

## Status

| item | function (Taxonomy v0.8) | learning paradigm | evidence_level | S verdict (seed 777) | value |
|---|---|---|---|---|---|
| DynamicModelScaling | M01 perception.detection | supervised | from_scratch | pass | 0.556 mean over 12 seeds (range 0.526 - 0.593) |

## Method

One CenterNet trained with a random input size per optimiser step from {416, 512, 608}, evaluated at all three sizes (the runtime can switch resolution with the same weights).

Paper: Multi-scale training as in Redmon & Farhadi, YOLO9000 (arXiv:1612.08242)

## Results (FL36 test, 1,024 images)

| run | seed | S verdict | metric | value | loss first 10 % -> last 10 % | GPU-h | details |
|---|---|---|---|---|---|---|---|
| dynscale_ms | 777 | pass | mAP50@608 | 0.567 | 6.741 -> 0.938 | 0.64 | map50_by_size=416:0.538/512:0.565/608:0.567, sec_per_epoch=75.400, peak_vram_gb=0.840, params=14434489 |
| dynscale_ms_s778 | 778 | pass | mAP50@608 | 0.560 | 6.431 -> 0.937 | 0.63 | map50_by_size=416:0.512/512:0.548/608:0.560, sec_per_epoch=74.700, peak_vram_gb=0.840, params=14434489 |
| dynscale_ms_s779 | 779 | pass | mAP50@608 | 0.593 | 6.433 -> 0.941 | 0.62 | map50_by_size=416:0.531/512:0.579/608:0.593, sec_per_epoch=73.200, peak_vram_gb=0.840, params=14434489 |
| dynscale_ms_s780 | 780 | pass | mAP50@608 | 0.548 | 6.193 -> 0.953 | 0.67 | map50_by_size=416:0.502/512:0.532/608:0.548, sec_per_epoch=79.000, peak_vram_gb=0.840, params=14434489 |
| dynscale_ms_s781 | 781 | pass | mAP50@608 | 0.547 | 6.377 -> 0.954 | 0.66 | map50_by_size=416:0.504/512:0.524/608:0.547, sec_per_epoch=78.000, peak_vram_gb=0.840, params=14434489 |
| dynscale_ms_s782 | 782 | pass | mAP50@608 | 0.564 | 6.140 -> 0.953 | 0.66 | map50_by_size=416:0.496/512:0.541/608:0.564, sec_per_epoch=77.800, peak_vram_gb=0.840, params=14434489 |
| dynscale_ms_s783 | 783 | pass | mAP50@608 | 0.553 | 6.413 -> 0.948 | 0.66 | map50_by_size=416:0.501/512:0.538/608:0.553, sec_per_epoch=78.300, peak_vram_gb=0.840, params=14434489 |
| dynscale_ms_s784 | 784 | pass | mAP50@608 | 0.533 | 7.011 -> 0.933 | 0.65 | map50_by_size=416:0.506/512:0.531/608:0.533, sec_per_epoch=77.300, peak_vram_gb=0.840, params=14434489 |
| dynscale_ms_s785 | 785 | pass | mAP50@608 | 0.526 | 6.397 -> 1.005 | 0.66 | map50_by_size=416:0.474/512:0.511/608:0.526, sec_per_epoch=78.500, peak_vram_gb=0.840, params=14434489 |
| dynscale_ms_s786 | 786 | pass | mAP50@608 | 0.574 | 6.484 -> 0.937 | 0.66 | map50_by_size=416:0.530/512:0.556/608:0.574, sec_per_epoch=78.400, peak_vram_gb=0.840, params=14434489 |
| dynscale_ms_s787 | 787 | pass | mAP50@608 | 0.565 | 6.566 -> 0.956 | 0.66 | map50_by_size=416:0.516/512:0.546/608:0.565, sec_per_epoch=78.100, peak_vram_gb=0.840, params=14434489 |
| dynscale_ms_s788 | 788 | pass | mAP50@608 | 0.546 | 6.783 -> 0.973 | 0.66 | map50_by_size=416:0.502/512:0.541/608:0.546, sec_per_epoch=78.300, peak_vram_gb=0.840, params=14434489 |

Reference - fp32 reference (608 only):

| run | seed | S verdict | metric | value | loss first 10 % -> last 10 % | GPU-h | details |
|---|---|---|---|---|---|---|---|
| base_fp32 | 777 | pass | mAP50_FL36_36cls | 0.578 | 7.828 -> 0.908 | 0.83 | sec_per_epoch=98.600, peak_vram_gb=0.840, params=14434489 |
| base_fp32_s778 | 778 | pass | mAP50_FL36_36cls | 0.607 | 7.858 -> 0.893 | 0.83 | sec_per_epoch=98.800, peak_vram_gb=0.840, params=14434489 |
| base_fp32_s779 | 779 | pass | mAP50_FL36_36cls | 0.587 | 7.513 -> 0.915 | 0.81 | sec_per_epoch=97.000, peak_vram_gb=0.840, params=14434489 |
| base_fp32_s780 | 780 | pass | mAP50_FL36_36cls | 0.591 | 7.302 -> 0.915 | 0.86 | sec_per_epoch=102.600, peak_vram_gb=0.840, params=14434489 |
| base_fp32_s781 | 781 | pass | mAP50_FL36_36cls | 0.640 | 7.760 -> 0.852 | 0.86 | sec_per_epoch=102.600, peak_vram_gb=0.840, params=14434489 |
| base_fp32_s782 | 782 | pass | mAP50_FL36_36cls | 0.568 | 7.293 -> 0.925 | 0.84 | sec_per_epoch=100.500, peak_vram_gb=0.840, params=14434489 |
| base_fp32_s783 | 783 | pass | mAP50_FL36_36cls | 0.601 | 7.605 -> 0.879 | 0.84 | sec_per_epoch=100.400, peak_vram_gb=0.840, params=14434489 |
| base_fp32_s784 | 784 | pass | mAP50_FL36_36cls | 0.605 | 8.330 -> 0.880 | 0.85 | sec_per_epoch=100.900, peak_vram_gb=0.840, params=14434489 |
| base_fp32_s785 | 785 | pass | mAP50_FL36_36cls | 0.450 | 7.577 -> 1.039 | 0.87 | sec_per_epoch=103.300, peak_vram_gb=0.840, params=14434489 |
| base_fp32_s786 | 786 | pass | mAP50_FL36_36cls | 0.610 | 7.803 -> 0.861 | 0.86 | sec_per_epoch=102.300, peak_vram_gb=0.840, params=14434489 |
| base_fp32_s787 | 787 | pass | mAP50_FL36_36cls | 0.588 | 7.635 -> 0.921 | 0.85 | sec_per_epoch=101.900, peak_vram_gb=0.840, params=14434489 |
| base_fp32_s788 | 788 | pass | mAP50_FL36_36cls | 0.588 | 7.967 -> 0.929 | 0.86 | sec_per_epoch=102.000, peak_vram_gb=0.840, params=14434489 |

S verdict rule: completed; training loss of the last 10 % of the steps <= 0.8 x the first 10 % (1.05 for a fine-tune that starts from a converged model, 0.95-1.0 for adaptation); value >= the job's minimum (stored in `results/<run>/result.json`). `loss.jsonl` holds every step.

## Weights (Release v1.0)

| file | run | SHA-256 |
|---|---|---|
| dynscale_ms_model.pth | dynscale_ms | `71f4b51f06266ddde2e7fda566b77c754c6bb92846e9de50c5f0eedf29493103` |

## Reproduce

```bash
git clone https://github.com/Statera-Workshop/OD_Image_1-Stage_CenterNet od_repo && git -C od_repo checkout f323948   # FL36 generator + detector code
export P2_ROOT=$PWD/p2 P2_OD_REPO=$PWD/od_repo   # FL36: generate with od_repo/data_processing_fl36.py into $P2_ROOT/datasets
cd code && python data_prep.py fl36c && python data_prep.py semseg   # derived FL36-C / FL36_SemSeg
python det_train.py --method dynscale --name dynscale_ms --epochs 30 --lr 0.0001
```

Environment of the results: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4, torchvision 0.20.1. Detector, data, loss, post-processing and mAP50 come unchanged from Statera-Workshop/OD_Image_1-Stage_CenterNet (commit f323948); `code/` adds only the method and the per-step loss log.

## Limitations

- S level: one seed per row, no hyper-parameter search, short schedules (CenterNet 30 epochs; official 140).
- The data are small and controlled; nothing here is a robot, Jetson or driving-stack result.
- Laptop GPU numbers (time, memory) are for reference only.

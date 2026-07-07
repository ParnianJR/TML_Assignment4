# TML Assignment 4 - Watermark Forgery

This repository contains the notebook used for our best watermark-forgery submission.
The notebook estimates one transferable watermark pattern for each source set `WM_1` to
`WM_8`, applies the corresponding pattern to the assigned clean target images, and builds
the required flat `submission.zip` with 200 PNG files.

## Recreate the Result

Run `tml-assignmnet4.ipynb` top to bottom on Kaggle.

Recommended Kaggle settings:

- Accelerator: `2 x T4 GPU`
- Internet: `On`
- Python: Kaggle default Python 3 environment

Expected input layout:

```text
Dataset/
  clean_targets/
    1.png ... 200.png
  watermarked_sources/
    WM_1/
    WM_2/
    ...
    WM_8/
```

The notebook also auto-detects the same folders under `/kaggle/input`.

## Method

The final pipeline uses a residual/coherent calibrated forgery approach:

1. Load the 8 watermark source sets and 200 clean targets.
2. Estimate watermark residuals per source image.
3. Aggregate candidate patterns per watermark set using denoising, coherent Fourier
   aggregation, and the optional WmForger preference model.
4. Calibrate the extractor choice and watermark strength per set with a decoder-free
   proxy that combines round-trip residual correlation with LPIPS quality.
5. Forge all 200 target images according to the assignment mapping.
6. Save `/kaggle/working/submission.zip`.

The best run used these calibrated settings:

```text
WM_1 -> targets   1-25   denoise   beta=0.008
WM_2 -> targets  26-50   denoise   beta=0.008
WM_3 -> targets  51-75   denoise   beta=0.008
WM_4 -> targets  76-100  denoise   beta=0.012
WM_5 -> targets 101-125  coherent  beta=0.012
WM_6 -> targets 126-150  denoise   beta=0.008
WM_7 -> targets 151-175  denoise   beta=0.008
WM_8 -> targets 176-200  denoise   beta=0.008
```

## Output

After the final cells finish, the notebook creates:

```text
/kaggle/working/forged/          # 200 forged PNG images
/kaggle/working/submission.zip   # flat zip for leaderboard submission
```

The zip must contain exactly:

```text
1.png
2.png
...
200.png
```

with no subfolders or extra files.

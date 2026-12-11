# Digital-image-restoration
Digital Image Restoration: A Comparison of Techniques for Noisy, Blurred and Damaged Photographs

Author: Leslie Foncham Mbunda
Institution: Savonia University of Applied Sciences, Kuopio, Finland
Degree programme: Bachelor of Engineering, Internet of Things
Language / tool: MATLAB + Image Processing Toolbox

1. Project overview

This project compares classic digital image restoration techniques on one colour photograph. The MATLAB script image_restoration_comparison.m does four things:

Loads a clean photo and uses it as the reference image (the "ground truth").
Creates four degraded versions of the photo.
Restores each degraded image with several restoration techniques.
Measures every result objectively with PSNR, SSIM and run time, then saves figures and a results table.

Because the clean original is known, the quality of each method can be measured exactly instead of being judged only by eye.

2. Degradations and techniques compared
#	Degradation	How it is created	Restoration techniques
A	Gaussian noise	imnoise(I,'gaussian',0,0.01)	Mean filter 3×3, Gaussian filter (sigma = 1), Median filter 3×3, Wiener filter 5×5 (wiener2), Bilateral filter (imbilatfilt), Non-local means (imnlmfilt)
B	Salt & pepper noise	imnoise(I,'salt & pepper',0.05)	Mean filter 3×3, Gaussian filter, Median filter 3×3, Median filter 5×5, Adaptive median (custom), Wiener filter 5×5
C	Motion blur + slight noise	fspecial('motion',21,11) + imfilter + noise (var 1e-4)	Unsharp masking, Inverse filter, Wiener deconvolution (deconvwnr), Regularized / Tikhonov (deconvreg), Lucy-Richardson (deconvlucy), Blind deconvolution (deconvblind)
D	Physical damage (scratches + blotches)	Random lines and spots set to white	Median filter 5×5, Region fill (regionfill), Coherence-transport inpainting (inpaintCoherent), Exemplar-based inpainting (inpaintExemplar)

Each degradation also gets a "No restoration (degraded)" row in the results, which serves as the baseline.

3. Evaluation metrics
Metric	Meaning	Better when
PSNR (Peak Signal-to-Noise Ratio, dB)	Pixel-level error compared with the original	Higher
SSIM (Structural Similarity Index, 0–1)	Similarity of structure, contrast and brightness, closer to human perception	Closer to 1
PSNR gain (dB)	Improvement over the degraded image	Higher (negative = made it worse)
Time (s)	Processing time of the method	Lower

SSIM is calculated per colour channel (R, G, B) and averaged.

4. Requirements
MATLAB R2020b or newer. MATLAB Online also works.
Image Processing Toolbox

To check, type ver in the MATLAB Command Window and look for Image Processing Toolbox. If it is missing, go to Home → Add-Ons → Get Add-Ons and install it.

5. Folder structure
ImageRestoration/
├── image_restoration_comparison.m    <- main script
├── amazing-natural-view-photo.jpg    <- input photo (reference image)
├── README.md                         <- this file
└── results/                          <- created automatically when the script runs
    ├── 0_degradations.png
    ├── 1_gaussian_noise.png
    ├── 2_salt_pepper.png
    ├── 3_motion_blur.png
    ├── 4_damage.png
    ├── 5_psnr_summary.png
    ├── restoration_results.csv
    └── <degradation>_<method>.png    <- every restored image
6. How to run
Create a folder, for example Documents\ImageRestoration.
Put image_restoration_comparison.m and your photo in that folder. The photo must be named exactly amazing-natural-view-photo.jpg, or you can change imageFile in the script.
Open MATLAB and use the Current Folder panel to go to that folder.
Double-click image_restoration_comparison.m to open it in the Editor.
Click Run (or press F5). If MATLAB asks, choose Change Folder.
Wait about 1–3 minutes. Progress is printed in the Command Window, and six figure windows open.
Open the results folder to find the saved figures and restoration_results.csv. The CSV opens in Excel.

MATLAB Online: sign in at matlab.mathworks.com with your school account, upload both files with Upload, open the script and click Run.

7. Adjustable parameters

All settings are in Section 1 at the top of the script:

Variable	Default	Description
imageFile	'amazing-natural-view-photo.jpg'	Input photo
maxSize	512	Longest image side in pixels (smaller is faster)
gaussVar	0.01	Variance of Gaussian noise
spDensity	0.05	Share of salt & pepper pixels (0.05 = 5 %)
blurLen	21	Motion blur length in pixels
blurAngle	11	Motion blur angle in degrees
blurNoise	1e-4	Noise added after blurring

rng(42) fixes the random numbers, so every run gives identical results. This means results stay comparable when you change one setting at a time.

8. Output explained

Command Window: one line per method, for example:

Gaussian noise  | Non-local means                | PSNR  29.84 dB | SSIM 0.842 | 1.35 s

followed by the full results table and the best method per degradation (highest SSIM).

Figures:

File	Content
0_degradations.png	Original, the four degraded images and the damage mask
1_gaussian_noise.png – 4_damage.png	Original, degraded and every restored result, each labelled with its PSNR
5_psnr_summary.png	Bar charts of PSNR for every method, grouped by degradation

Table: restoration_results.csv with the columns Degradation, Method, PSNR_dB, SSIM, PSNR_gain_dB, Time_s.

9. Expected findings
Gaussian noise: Non-local means and Wiener filtering usually perform best. Mean and Gaussian filters reduce noise but blur edges.
Salt & pepper noise: Median filters clearly outperform linear filters because they discard extreme values instead of averaging them. The adaptive median preserves the most detail because it replaces only the noisy pixels.
Motion blur: The plain inverse filter amplifies noise and gives poor results. Wiener and regularized deconvolution balance sharpening against noise. Lucy-Richardson is also strong. Blind deconvolution does not know the blur kernel, so it is usually somewhat weaker.
Damage: Inpainting (coherent and exemplar) reconstructs missing regions far more naturally than filtering. Exemplar-based inpainting handles texture best but is the slowest.

Actual numbers depend on the photo and parameters, so use the values from your own run in the report.

10. Code structure
Part	Purpose
Section 1 – Settings	All adjustable parameters
Section 2 – Load image	Read, convert to RGB double [0,1], resize
Section 3 – Degradations	Create noisy, blurred and damaged images
Section 4 – Restoration	Run all methods for A, B, C and D
Section 5 – Results	Table, CSV, summary chart, best methods
runMethods	Runs each method with timing and error handling, then saves outputs
quality	Computes PSNR and channel-averaged SSIM
perChannel	Applies 2-D filters (median, Wiener, region fill) to each RGB channel
adaptiveMedian	Custom adaptive median filter for impulse noise
makeDamageMask	Generates random scratches and blotches
showComparison	Builds and saves the comparison figures
11. Troubleshooting
Problem	Solution
Unable to find file ...jpg	Check the photo name and make sure the Current Folder is the project folder
Undefined function 'imnlmfilt', 'psnr' or 'ssim'	Install the Image Processing Toolbox
Undefined function 'inpaintExemplar', 'exportgraphics' or 'tiledlayout'	MATLAB is older than R2020b; update or use MATLAB Online
A warning that a method "failed"	The script skips that method and continues; check the warning text
Script runs slowly	Lower maxSize (e.g. 400)

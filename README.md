<div align="center">

# XR Classroom

### A Real-World Dynamic Multi-View Classroom Dataset Captured with Heterogeneous RGB Cameras for 3D/4D Gaussian Splatting

Soo-Been Jo<sup>1</sup> · Yeongil Ryu<sup>1</sup> · Isaac Yang<sup>1</sup> · Reagan Koo<sup>1</sup> · Seung Huk Ahn<sup>1</sup> · Ye-Eun Yeom<sup>1</sup> · Eun-Seok Ryu<sup>1</sup>

<sup>1</sup>Intelligent Multimedia Computing Laboratory (IMCLab), Department of Immersive Media Engineering, Sungkyunkwan University

![Status](https://img.shields.io/badge/status-Scenarios%201%20%26%202%20released-brightgreen)
![Views](https://img.shields.io/badge/views-44-blue)
![Modality](https://img.shields.io/badge/modality-RGB-green)
![License](https://img.shields.io/badge/license-CC%20BY--NC%204.0-lightgrey)

**Version:** October 2026 · **Source:** [Download Dataset](http://gofile.me/6uap5/0BDK8PYXa)

</div>

<!--
TEASER: uncomment after adding the file.
Recommended: a short looping GIF/MP4 of a 4DGS free-viewpoint render (camera orbiting while the lecturer moves), ~800 px wide, < 10 MB.

<p align="center">
  <img src="images/teaser.gif" width="90%" alt="XR Classroom teaser">
</p>
-->

---

## 📢 News

- **[2026.11]** Evaluation views updated to Test sets A and B (three ceiling + three eye-level views each), and a mapping from data folders to device IDs added ([`camera_ids.json`](camera_ids.json)).
- **[2026.11]** XR Classroom received the **Best Research Award** at the 2026 Annual Research Review of the Department of Immersive Media Engineering, Sungkyunkwan University.
- **[2026.10]** Dataset documentation and data packages for Scenarios 1 and 2 (single frame, compatible, original) released. Trained 3DGS models are coming soon.
- **[2026.08]** XR Classroom was presented at the 2026 KACE Summer Conference (Korean Association of Computer Education).

---

## ✨ Highlights

- **Real-world lecture, not a studio:** An instructor and multiple learners moving at the same time in an actual classroom, with continuous mutual occlusions and a room-scale capture area.
- **Heterogeneous camera rig:** Ceiling-mounted Basler industrial cameras and eye-level Intel RealSense cameras with different resolutions, fields of view, and color responses.
- **44 synchronized surrounding views:** All cameras face the center of the classroom and surround it from all sides at two different heights.
- **Original and compatible versions:** The original heterogeneous videos, plus a version with all views unified to 1920 × 1080 for existing training pipelines.
- **Built for 3D/4D Gaussian Splatting:** Supports static 3DGS and dynamic 4DGS training, with two recommended sets of held-out views for novel view synthesis.

---

## 🖼️ Visual Overview

### Capture Space
<p align="center"><img src="images/capture_space.jpg" width="85%" alt="Capture space"></p>
<p align="center"><em>The classroom used for capture, with Basler camera rigs fixed to the ceiling. Intel RealSense cameras were mounted on tripods extended to 152.4 cm on the learner side for each capture session (not shown).</em></p>

### Camera Layout
<p align="center"><img src="images/camera_layout_top.png" width="75%" alt="Camera layout (oblique view)"></p>
<p align="center"><img src="images/camera_layout_side.png" width="95%" alt="Camera layout (side view)"></p>
<p align="center"><em>Estimated camera poses of all 44 views (VGGT). Top: oblique view of the cameras surrounding the classroom. Bottom: side view showing the ceiling-mounted and eye-level camera rows.</em></p>

### Capture Environment
<p align="center"><img src="images/capture_environment.png" width="90%" alt="Capture environment"></p>
<p align="center"><em>Reconstructed classroom point cloud with estimated camera poses.</em></p>

### Multi-View Samples
<p align="center"><img src="images/multiview_atlas.jpg" width="100%" alt="All 44 views labeled by folder and camera type"></p>
<p align="center"><em>One synchronized frame of Scenario 2 from all 44 views. Each label gives the data folder and the camera type and height: ceiling-mounted Basler cameras (<code>cam01</code>–<code>cam19</code>) and eye-level RealSense cameras (<code>cam20</code>–<code>cam44</code>). The two types differ in viewpoint height, field of view, and color response. Device IDs are listed under Camera Indexing.</em></p>

### Reconstruction
<p align="center"><img src="images/render.png" width="80%" alt="Render result"></p>
<p align="center"><em>Free-viewpoint render of the lecture scene from a 3DGS model trained on all 44 views (qualitative result).</em></p>

---

## 🏫 Overview

**XR Classroom** is a multi-view dataset captured in a real classroom at Sungkyunkwan University. It provides synchronized dynamic sequences of two lecture scenarios, recorded simultaneously from 44 views of heterogeneous RGB cameras, for research on 3D/4D Gaussian Splatting, novel view synthesis, and volumetric video.

Widely used public multi-view datasets mostly capture a single object or a small space densely, and representative dynamic multi-view datasets use a single camera type in a forward-facing arrangement. XR Classroom instead surrounds a real lecture space from all sides with wide inter-view spacing and two camera types, while an instructor and multiple learners move at the same time.

The dataset contributes:
1. **Real classroom domain:** Dynamic lecture scenes for 3D/4D Gaussian training and evaluation.
2. **Simultaneously captured multi-view video:** A basis for volumetric video compression and streaming research.
3. **Heterogeneous camera configuration:** Unlike datasets with a unified camera type, resolution, and camera parameters, it supports research on pose estimation and reconstruction pipelines that are robust to heterogeneous conditions.

---

## 📷 Capture Setup

A total of 45 cameras were installed: 20 Basler and 25 RealSense. The dataset consists of **44 views**, excluding one Basler view (Basler view 08) that had a capture error.

| | Basler | Intel RealSense |
|---|---|---|
| Model | acA2500-60uc | L515 |
| Installed cameras | 20 | 25 |
| Views in dataset | 19 (1 erroneous view excluded) | 25 |
| Mounting | Fixed to the ceiling (rigs of 5 per wall) | Tripods extended to 152.4 cm (learner side) |
| Camera servers | 4 | 5 |
| Resolution (original version) | 1952 × 1088 | 1920 × 1080 |
| Resolution (compatible version) | 1920 × 1080 | 1920 × 1080 |
| Frame rate (as captured) | ~19.8 fps (50.6 ms interval, from camera timestamps) | 30 fps |

- **Modality:** RGB only. Depth streams of the RealSense cameras and audio are not included.
- **Camera arrangement:** All cameras face the center of the lecture space, and their positions and orientations are fixed during capture.
- **Acquisition:** The cameras are distributed across 9 camera servers (5 cameras each) and captured simultaneously. The Basler servers sit on the ceiling rig (5 m USB 3.0 cables); each RealSense camera connects to a nearby server with a 0.5 m cable to prevent dropped frames.
- **Synchronization:** Cameras of the same type are synchronized by our in-house software. Across the two camera types, frames are aligned afterward using a common event visible to all cameras: one studio light (ML100Bi) switched off once, while the classroom ceiling lights stayed on.

---

## 🎬 Lecture Scenarios

| Scenario | Description | Released frames |
|---|---|---|
| Scenario 1 | The instructor explains using a physical teaching aid (a robot), and learners watch and study it. | 300 (10 s) |
| Scenario 2 | During the lecture, some learners engage in off-task activities (e.g., reading comics, using a smartphone) that are hard to notice from the instructor's frontal viewpoint. | 300 (10 s) |

<p align="center"><img src="images/scenarios.jpg" width="100%" alt="Scenario 1 and Scenario 2"></p>
<p align="center"><em>The same real captured view (cam06, Basler view 06) from each scenario, taken from frame 400 of the raw capture. Orange boxes mark off-task activities in Scenario 2 that are hard to notice from the instructor's viewpoint. Brightness adjusted and annotations added for visualization only.</em></p>

Each scenario was captured for about 20 seconds. The released sequence is the interval that is synchronized across all 44 views (10 seconds, 300 frames at 30 fps, for each scenario). The scenes include diverse body motions, such as raising a hand to ask a question, taking notes, observing a teaching aid, talking to a learner sitting behind, and lowering the head. They also contain:

- **Mutual occlusions** between the instructor and multiple learners
- **Two viewpoint heights and fields of view** from ceiling-mounted and eye-level cameras
- **View-dependent and high-frequency regions** such as reflections from indoor lighting, electronic screens, and detailed textures of teaching aids

---

## ⏱️ Temporal Synchronization

All released frames are on a common **30 fps timeline** (300 frames, ~10 s per scenario).

- **RealSense (30 fps):** each released frame is one captured frame.
- **Basler (~19.8 fps):** each released frame is the captured frame nearest in time, so about one in three Basler frames in the released sequence repeats the previous frame. These repeats reflect the native capture rate, not missing data.
- **Validation (Scenario 1, recorded timestamps over the 300 released frames):** the 25 RealSense cameras keep fixed phases between −11 and +21 ms relative to their median (spread: mean 32.3 ms, maximum 32.7 ms, i.e. about one 30-fps frame); the Basler nearest-frame error stays within ±25 ms; and the selected Basler frames lag the selected RealSense frames by 8.7 ms on average (−18.7 to +36.1 ms per frame).
- **Validation (Scenario 2, image motion):** motion-energy cross-correlation between the raw Basler and raw RealSense sequences gives r = 0.97 at zero lag and a maximum of r = 0.98 at +0.06 s (within one Basler frame interval).
- **Frame mapping:** `XRC_S1_frame_map.csv` and `XRC_S2_frame_map.csv` in the scenario folders list, for every camera and released frame, the index of the source frame in the raw recording.

---

## 📦 Dataset Availability

All packages are available in the [dataset folder](http://gofile.me/6uap5/0BDK8PYXa). The files of each package are listed below.

| Item | Description |
|---|---|
| Multi-view video | RGB videos from 44 views (original / compatible versions, no audio) |
| Camera parameters | Per-view intrinsic and extrinsic parameters estimated with COLMAP (`sparse/0`), plus `poses_bounds.npy` for the compatible version |
| Supported training | Static-frame 3DGS and dynamic-sequence 4DGS |
| Evaluation views | Two recommended sets of held-out views (see below) |

Each scenario folder contains the packages below. Start with the single-frame package if your connection is slow. Large packages are split into parts so that each file can be downloaded separately. Compatible parts 01–04 contain `cam01`–`cam11`, `cam12`–`cam22`, `cam23`–`cam33`, and `cam34`–`cam44`; the original package is split into Basler (`cam01`–`cam19`) and RealSense (`cam20`–`cam44`). File sizes are shown as displayed by the download server (1 GB = 1024³ bytes, 1 MB = 1024² bytes).

#### Scenario 1

| Package | Description | Size | Download |
|---|---|---:|:---:|
| Single frame | One synchronized frame (frame 0) from all 44 views, with camera parameters | 128.1 MB | [Download](http://gofile.me/6uap5/aR78GUPFt) |
| Compatible part 01 | `cam01`–`cam11`, full sequence, 1920 × 1080, undistorted, with camera parameters | 9.50 GB | [Download](http://gofile.me/6uap5/eICHAuJRy) |
| Compatible part 02 | `cam12`–`cam22`, full sequence, 1920 × 1080, undistorted, with camera parameters | 9.29 GB | [Download](http://gofile.me/6uap5/B2XfuX9Sd) |
| Compatible part 03 | `cam23`–`cam33`, full sequence, 1920 × 1080, undistorted, with camera parameters | 7.96 GB | [Download](http://gofile.me/6uap5/yfFFG5CXP) |
| Compatible part 04 | `cam34`–`cam44`, full sequence, 1920 × 1080, undistorted, with camera parameters | 7.99 GB | [Download](http://gofile.me/6uap5/iGuJPpNB5) |
| Original (Basler) | `cam01`–`cam19`, full sequence, native 1952 × 1088, with camera parameters | 18.04 GB | [Download](http://gofile.me/6uap5/eRbKKTBWM) |
| Original (RealSense) | `cam20`–`cam44`, full sequence, native 1920 × 1080, with camera parameters | 17.38 GB | [Download](http://gofile.me/6uap5/5muulRTVa) |
| PLY | Trained 3DGS model (trained on all 44 views, not for NVS evaluation) | – | Coming soon |

The frame map (`XRC_S1_frame_map.csv`) and checksums (`SHA256SUMS.txt`) are in the [Scenario 1 folder](http://gofile.me/6uap5/5FZ8G19FP).

#### Scenario 2

| Package | Description | Size | Download |
|---|---|---:|:---:|
| Single frame | One synchronized frame (frame 0) from all 44 views, with camera parameters | 128.4 MB | [Download](http://gofile.me/6uap5/0lX7K9PVM) |
| Compatible part 01 | `cam01`–`cam11`, full sequence, 1920 × 1080, undistorted, with camera parameters | 9.49 GB | [Download](http://gofile.me/6uap5/qAcBQ2SXR) |
| Compatible part 02 | `cam12`–`cam22`, full sequence, 1920 × 1080, undistorted, with camera parameters | 9.28 GB | [Download](http://gofile.me/6uap5/9kx1S8mKN) |
| Compatible part 03 | `cam23`–`cam33`, full sequence, 1920 × 1080, undistorted, with camera parameters | 7.98 GB | [Download](http://gofile.me/6uap5/welqyMWdb) |
| Compatible part 04 | `cam34`–`cam44`, full sequence, 1920 × 1080, undistorted, with camera parameters | 7.99 GB | [Download](http://gofile.me/6uap5/ePYxbqtDx) |
| Original (Basler) | `cam01`–`cam19`, full sequence, native 1952 × 1088, with camera parameters | 18.04 GB | [Download](http://gofile.me/6uap5/zs0m36Uzh) |
| Original (RealSense) | `cam20`–`cam44`, full sequence, native 1920 × 1080, with camera parameters | 18.66 GB | [Download](http://gofile.me/6uap5/Xo59QmmvW) |
| PLY | Trained 3DGS model (trained on all 44 views, not for NVS evaluation) | – | Coming soon |

The frame map (`XRC_S2_frame_map.csv`) and checksums (`SHA256SUMS.txt`) are in the [Scenario 2 folder](http://gofile.me/6uap5/0MBmuH3mk).

The single frame is one instant of the dynamic sequence (released frame 0), so it can be used directly for static 3DGS training. Each zip extracts into a package folder (e.g., `XRC_S2_compatible/`), and every zip of a package contains the same camera parameter files (`sparse/0`, `cameras.csv`), so a single part is usable on its own and all parts can be extracted into the same location (`unzip -o`). Each scenario folder also includes `SHA256SUMS.txt` for verifying downloads (`sha256sum -c SHA256SUMS.txt --ignore-missing`).

```
XR-Classroom/
├── scenario_1/
│   ├── XRC_S1_single_frame.zip
│   ├── XRC_S1_compatible_part01.zip, ...
│   ├── XRC_S1_original_basler.zip
│   ├── XRC_S1_original_realsense.zip
│   ├── XRC_S1_3dgs.ply              (coming soon)
│   ├── XRC_S1_frame_map.csv
│   └── SHA256SUMS.txt
└── scenario_2/
    └── ...
```

For questions or collaboration, please contact [josubin@skku.edu](mailto:josubin@skku.edu).

### Original and Compatible Versions

- **Original version:** The core of the dataset. It keeps the native resolution of each camera type (Basler 1952 × 1088, RealSense 1920 × 1080), and frames are **not undistorted**. Camera parameters are provided as a COLMAP model (`sparse/0`, `SIMPLE_RADIAL`); for Basler views the principal point is shifted by (+16, +4) px to native-resolution coordinates.
- **Compatible version:** All views are unified to 1920 × 1080 for existing dynamic-scene pipelines that assume the same input resolution. The Basler 1952 × 1088 frames are center-cropped by 16 pixels on the left and right and 4 pixels on the top and bottom, and all views are then **undistorted to a `PINHOLE` model** (principal point at the image center, per-camera focal length; at most 2.1% zoom, no black borders). Camera parameters are provided as a COLMAP model (`sparse/0`) and as `poses_bounds.npy` (N3DV/LLFF format, one row per camera from `cam01` to `cam44`, with per-camera focal length).
- **Color:** All versions keep the **original captured colors**. No color correction is applied, so the color differences between camera types are preserved for research on heterogeneous-camera pipelines.

### Recommended Evaluation Views

Two sets of held-out views are defined. Each holds out three ceiling (Basler) and three eye-level (RealSense) views, and the remaining 38 views form the training pool.

| Test set | Rule | Folders (use in code) | Device IDs |
|---|---|---|---|
| A (standard) | every 8th view in folder order (llffhold = 8) | `cam01`, `cam09`, `cam17`, `cam25`, `cam33`, `cam41` | cam01, cam10, cam18, cam26, cam34, cam42 |
| B (height-matched) | Basler views at the centers of the rig sides + RealSense views facing the same directions | `cam03`, `cam12`, `cam17`, `cam22`, `cam37`, `cam43` | cam03, cam13, cam18, cam23, cam38, cam44 |

Test set A follows the common novel-view-synthesis convention and suits comparisons with other methods. Test set B compares ceiling and eye-level views of the same scene regions and suits studies of camera height and camera type. The RGB frames of the held-out views must not be used for initial point generation, color correction, or model optimization; use them only to evaluate novel view synthesis after training. Please report results for each held-out view together with the means, because PSNR differs by several decibels between held-out views.

Earlier versions of this README recommended holding out only the three Basler views `cam03`, `cam12`, and `cam17`; Test set B contains these three views.

Note: the provided COLMAP 3D points (`points3D.txt`) were triangulated from all 44 views, including the held-out views. Camera poses of the held-out views are required for evaluation and are not affected. For a strict protocol, re-triangulate the points from the 38 training views with the provided poses fixed (e.g., COLMAP `point_triangulator`). A training-view-only point cloud will be added in a future release.

### Camera Indexing

Views are stored as `cam01` to `cam44` in the Neural 3D Video (N3DV) layout, so the data can be loaded directly by N3DV-compatible 3D/4D Gaussian Splatting code. The folders number the 44 recorded views consecutively. Device IDs label the 45 installed cameras: Basler `cam01`–`cam20` and RealSense `cam21`–`cam45`, where Basler `cam08` recorded no data. Folder `camN` therefore equals device `camN` for N ≤ 7, and device = folder + 1 for N ≥ 8. [`camera_ids.json`](camera_ids.json) lists every folder with its device ID and its per-family view number, and `cameras.csv` in each package gives the same mapping.

| Folders | Camera type | Device IDs | Per-family view numbers |
|---|---|---|---|
| `cam01` – `cam07` | Basler (ceiling) | cam01 – cam07 | Basler views 01–07 |
| `cam08` – `cam19` | Basler (ceiling) | cam09 – cam20 | Basler views 09–20 (view 08 excluded) |
| `cam20` – `cam44` | RealSense (eye level) | cam21 – cam45 | RealSense views 01–25 |

The cameras were not moved between the two scenarios (frame-to-frame image registration between Scenario 1 and Scenario 2 shows a maximum shift of 0.09 px across all 44 views), so both scenarios share the same camera parameters. The cameras are static, so each COLMAP model contains one image entry per camera (named `camNN.png`) that applies to every frame `camNN/0000.png` – `camNN/0299.png`. In the single-frame package the images are stored as `images/camNN.png`, so the folder can be used directly with the original 3DGS code (`train.py -s <folder>`).

---

## 📄 Citation

If you use or refer to this dataset, please cite:

Soo-Been Jo, Yeongil Ryu, Isaac Yang, Reagan Koo, Seung Huk Ahn, Ye-Eun Yeom, Eun-Seok Ryu, "XR Classroom: A Multi-view Dataset for a 3D Neural Representation-Based Educational Platform," *Proceedings of the 58th KACE Summer Conference*, vol. 30, no. 2, Aug. 2026. (in Korean) [[PDF]](https://imclab.skku.edu/MCSL/wp-content/uploads/2026/09/XR-Classroom-3%EC%B0%A8%EC%9B%90-%EB%89%B4%EB%9F%B4-%EB%A6%AC%ED%94%84%EB%A0%88%EC%A0%A0%ED%85%8C%EC%9D%B4%EC%85%98-%EA%B8%B0%EB%B0%98-XR-%EA%B5%90%EC%9C%A1-%ED%94%8C%EB%9E%AB%ED%8F%BC%EC%9D%84-%EC%9C%84%ED%95%9C-%EB%A9%80%ED%8B%B0%EB%B7%B0-%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%85%8B.pdf)

```bibtex
@inproceedings{jo2026xrclassroom,
  author    = {Soo-Been Jo and Yeongil Ryu and Isaac Yang and Reagan Koo and Seung Huk Ahn and Ye-Eun Yeom and Eun-Seok Ryu},
  title     = {{XR Classroom}: A Multi-view Dataset for a {3D} Neural Representation-Based Educational Platform},
  booktitle = {Proceedings of the 2026 Summer Conference of the Korean Association of Computer Education (KACE)},
  volume    = {30},
  number    = {2},
  year      = {2026},
  month     = aug,
  note      = {in Korean}
}
```

<!-- TODO: add pages once the proceedings are indexed (KoreaScience / DBpia). -->

The capture system and the free-viewpoint rendering pipeline are described in:

Soo-Been Jo, Yeongil Ryu, Isaac Yang, Reagan Koo, Eun-Seok Ryu, "Development of XR Educational Platform by Using 3D Neural Representation," *Proceedings of the 58th KACE Summer Conference*, vol. 30, no. 2, Aug. 2026. (in Korean) [[PDF]](https://imclab.skku.edu/MCSL/wp-content/uploads/2026/09/3%EC%B0%A8%EC%9B%90-%EB%89%B4%EB%9F%B4-%EB%A6%AC%ED%94%84%EB%A0%88%EC%A0%A0%ED%85%8C%EC%9D%B4%EC%85%98-%EA%B8%B0%EC%88%A0%EC%9D%84-%EC%9D%B4%EC%9A%A9%ED%95%9C-%EC%B0%A8%EC%84%B8%EB%8C%80-XR-%EA%B5%90%EC%9C%A1-%ED%94%8C%EB%9E%AB%ED%8F%BC.pdf)

---

## 📜 License

This dataset is released under the [Creative Commons Attribution-NonCommercial 4.0 International License (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/).

- You may use, share, and adapt the dataset for **non-commercial research and educational purposes** without prior permission.
- Please **cite** the paper listed above when you use the dataset.
- The dataset was captured with the consent of all participants. Do not use it to identify, track, or profile the individuals who appear in it.

---

## 🙏 Acknowledgment

This work was supported by the National Research Foundation of Korea (NRF) grant funded by the Korea government (MSIT) in 2025 (No. RS-2024-00457605). This work was also supported by the Seoul Anchor Center, funded by the Ministry of Education and the Seoul Metropolitan Government in 2026, as part of the Regional Growth Talent Development System (ANCHOR) COSS (No. 2026-ANCHOR-01-113).

We thank our IMCLab members Yeong-Gyu Kim, Priyanka Muthukumaran, Uijoon Jeong, Yuchan Cho, Yeong Hun Jeong, and Inseo Jang for participating in the recorded lecture scenarios and for their help with the capture setup.

---

## 🔗 Contact & Related Links

- **Contact:** Soo-Been Jo ([josubin@skku.edu](mailto:josubin@skku.edu))
- **IMCLab, Sungkyunkwan University:** https://imclab.skku.edu/
- **Other IMCLab datasets:** VRrooms (IPIU 2025), [Library](https://github.com/reagan99/Library) (IEEE VR 2026 Workshops)

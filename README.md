# Automated Patient Anonymization Pipeline for Long-Form Clinical Videos

> **A computer vision and hardware-accelerated video processing workflow built to automatically apply privacy sunglasses to patients in multi-hour orthodontic case review recordings—without touching presenters, 3D dental models, or audio.**

> [!NOTE]
> **Current Scope (Stage 1):** At this stage, automated anonymization is intentionally applied **exclusively to frontal facial angles**. Side-profile views are left untouched by the pipeline and finished manually in post-production to guarantee zero distortion or false positives.

---

## 📌 Overview

In clinical education and orthodontic case roundtables, instructors frequently review patient records (such as **Invisalign ClinCheck** setups and clinical slide decks) on screen. Before publishing these recordings, every patient's identity must be protected while keeping the presenters, clinical commentary, and 3D dental models completely unobstructed.

Manually keyframing privacy masks in an NLE (like Adobe Premiere Pro) across 2-hour 4K recordings (**160,000–190,000+ frames**) with constant scrolling, zoomed-in photo modals, and speaker cutaways is slow, repetitive, and prone to human error.

This project solves that bottleneck with an automated, context-aware computer vision pipeline tailored specifically for clinical screen-share recordings.

---

## 🎬 Visual Showcase

### 1. Presenter & 3D Dental Model Protection
The pipeline accurately distinguishes clinical patient photos from the presenter's webcam feed and 3D dental arches—leaving both completely untouched. *(Note: the side-profile glasses in the top-left of this clip were added manually in post-production, as Stage 1 automates frontal angles only.)*

![Frontal anonymization with presenter and 3D teeth untouched](./gif-1.gif)

### 2. Multi-Face Simultaneous Detection
Handles multiple frontal patient views at once (both the sidebar thumbnail and the enlarged comparison view) without triggering on adjacent 3D tooth models.

![Multi-face simultaneous anonymization](./gif-2.gif)

### 3. Scroll Tracking on Partially Cropped Faces
Dedicated sidebar ROI detection keeps the privacy overlay locked onto frontal faces even when partially cropped during active scrolling.

![Scroll tracking on partially cropped frontal face](./gif-3.gif)

---

## 🎯 The Problem with Generic Face-Tracking Tools

Standard video-editing auto-blur or generic face-detection tools break down in dental and clinical screen recordings for four reasons:

1. **False Positives on Dental Anatomy:** Generic detectors frequently mistake 3D dental arches, intraoral scans, and open-mouth clinical photos for human faces.
2. **Speaker Collisions:** Presenters appear both in full-screen camera cutaways and in Picture-in-Picture (PiP) webcam overlays—they must never be anonymized.
3. **Micro-Jitter & Ghosting:** Frame-by-frame landmark noise makes overlays visibly tremble on static patient photos, while naive temporal smoothing leaves "ghost" glasses behind after a photo closes or scrolls away.
4. **Extreme Profile Distortion:** 90° side-profile clinical photos cause 2D/3D landmark detectors to misalign eye coordinates, producing oversized or vertically rotated overlays.

---

## 🏗️ Pipeline Architecture

*(High-level system design — implementation details omitted)*

```mermaid
flowchart LR
    A["Input Video (4K / HD)"] --> B["Frame Context Classifier"]
    B -- "Full-Screen Speaker" --> F["Pass-Through Frame"]
    B -- "Clinical Screen Share" --> C["Dual-Pass Face Mesh Detection"]
    C --> D["Pose, Webcam & NMS Filtering"]
    D --> E["Deadzone Temporal Stabilization"]
    E --> G["Alpha-Blended Overlay"]
    F --> H["Hardware H.264 Encode + Audio Copy"]
    G --> H
```

### Core Stages
1. **Frame Context Classification:** Distinguishes active computer screen shares from full-screen speaker camera shots (using UI/taskbar visual signatures) so full-screen presenters are bypassed at full decode speed.
2. **Dual-Pass Detection (Full Frame + Sidebar ROI):** Runs 3D facial landmark detection on both the full frame (capturing zoomed-in photo modals and slides) and a dedicated cropped region of the patient photo sidebar (catching smaller thumbnails and partially cropped faces during scrolling).
3. **Geometric & Spatial Filtering (Frontal-Only Scope):**
   - Excludes the speaker's PiP webcam zone.
   - Enforces strict 3D head-pose bounds (yaw and roll thresholds) so **only frontal faces** are processed automatically in Stage 1.
   - Applies distance-based **Non-Maximum Suppression (NMS)** to prevent duplicate overlays on the same face.
4. **Deadzone Temporal Stabilization:** Locks overlay coordinates, scale, and rotation completely static when frame-to-frame delta falls below an adaptive deadzone threshold—eliminating jitter on still photos while smoothly tracking real scroll motion with zero ghosting when a photo disappears.
5. **Hardware-Accelerated Rendering:** Streams processed frames directly to FFmpeg using Apple `h264_videotoolbox` hardware encoding while copying the original AAC stereo audio track untouched.

---

## 🧠 Key Engineering Trade-Offs & Lessons Learned

### 1. Human-in-the-Loop Pragmatism (Frontal-Only Automation in Stage 1)
Attempting to force computer vision onto 90° clinical side profiles led to inconsistent sizing and occasional angle artifacts. Instead of over-engineering a fragile profile heuristic, Stage 1 was intentionally scoped to **automate 100% of frontal faces cleanly** and leave side profiles untouched for quick, intentional finishing in Premiere Pro.

### 2. Balancing Sensitivity vs. Intraoral False Positives
Lowering detection confidence helps catch partially cropped faces when scrolling through a sidebar, but also increases the risk of triggering on wide-open intraoral occlusal photos. Tuning confidence thresholds alongside anatomical pose checks and dedicated sidebar ROI passes proved critical for maintaining high recall without polluting 3D tooth models.

### 3. Resolution-Independent Deadzone Stabilization
A fixed pixel deadzone behaves differently at `3840x2160` vs. `1274x720`. Scaling the stabilization deadzone relative to both frame resolution and detected overlay width—and locking size and angle deltas alongside position—eliminated visible trembling across all output formats.

---

## 📊 Production Benchmarks & Team Impact

Tested on Apple Silicon (`h264_videotoolbox`) across real multi-hour clinical recordings:

| Recording Type | Resolution & FPS | Total Frames | Duration | Processing Time |
| :--- | :--- | :--- | :--- | :--- |
| **4K Clinical Roundtable** | `3840x2160` @ 25 FPS | 168,756 | 112.5 min | **~45.6 min** |
| **Widescreen Roundtable** | `2426x1516` @ 25 FPS | 191,187 | 127.5 min | **~43.6 min** |
| **Study Club ClinCheck** | `1274x720` @ 30 FPS | 38,361 | 21.3 min | **~7.7 min** |

- **Delivery Time Reduction:** A teammate on the editing team shared that adopting this automation cut final video turnaround time by **more than 1 full day**.
- **Audio Integrity:** 100% original audio preserved (`-c:a copy`, zero re-encoding).

---

## 🛠️ Tech Stack

- **Language:** Python
- **Computer Vision:** OpenCV, MediaPipe Face Landmarker (3D Facial Mesh)
- **Video & Audio Pipeline:** FFmpeg (`h264_videotoolbox` hardware acceleration)
- **Platform:** macOS (Apple Silicon)

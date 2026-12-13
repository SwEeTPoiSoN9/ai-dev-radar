---
title: "Detecting Image Duplication in Biomedical Papers with Computer Vision"
date: 2026-12-13T03:26:39Z
slug: "i-found-re-used-images-in-alzheimer-s-papers"
description: "An architectural breakdown of how automated image forensics and computer vision pipelines expose duplicated data in Alzheimer's research papers."
tags: ["AI", "Open Source", "Developer Tools"]
draft: false
---

Scientific reproducibility faces an ongoing crisis in biomedical literature. When Casey Handmer published his analysis detailing image reuse across Alzheimer's disease research papers, it resonated across both the scientific community and software engineering circles. Biomedical research relies heavily on visual data—specifically Western blots, immunohistochemistry micrographs, and flow cytometry plots—to prove therapeutic mechanisms. Unfortunately, manual peer review consistently fails to catch duplicated, rotated, spliced, or digitally altered image panels spread across thousands of journal articles.

Handmer’s findings demonstrate how accessible modern computer vision, feature extraction, and high-throughput scanning pipelines have become. What once required weeks of meticulous visual inspection by forensic whistleblowers can now be semi-automated using open-source tools, vector databases, and perceptual matching algorithms. For software engineers, this highlights an expanding domain: automated scientific forensics and validation pipelines.

---

## Key Technical Features & Architecture

Building a pipeline capable of detecting manipulated or duplicated imagery across a large corpus of scientific publications requires solving several core computer vision problems: segmenting embedded panels from composite PDF figures, producing invariant feature representations, and running pairwise comparisons at scale.

```
+------------------+      +-------------------+      +----------------------+
|  PDF Documents   | ---> |  Panel Splitting  | ---> |  Feature Extraction  |
|  (PMC / ArXiv)   |      |  (YOLO / OpenCV)  |      |  (SIFT / DINOv2)     |
+------------------+      +-------------------+      +----------------------+
                                                                |
                                                                v
+------------------+      +-------------------+      +----------------------+
| Verified Matches | <--- | RANSAC Geometric  | <--- |  Vector Index / ANN  |
|  (Human Review)  |      | Spatial Matching  |      |   (FAISS / HNSW)     |
+------------------+      +-------------------+      +----------------------+
```

### 1. Document Parsing and Sub-Figure Segmentation
Scientific papers rarely publish raw microscope captures as standalone files. Authors assemble multiple panels into complex, multi-row figures with lettered labels (A, B, C, D), scale bars, and text annotations.

* **PDF Ingestion:** Tools like `PyMuPDF` (Fitz) or `pdfplumber` extract raster images embedded inside the PDF stream. If images are stored as vector objects or downsampled composites, high-resolution rendering engines convert PDF pages into 300+ DPI bitmaps.
* **Bounding Box Segmentation:** A trained object detection model (often YOLOv8 or Faster R-CNN trained on biomedical figure datasets like PubLayNet) isolates individual panels, stripping away text markers, axis labels, and borders.
* **Artifact Filtering:** Non-experimental graphics—such as bar graphs, flowcharts, and circuit diagrams—are classified and discarded via lightweight ResNet classifiers to avoid polluting the search index.

### 2. Invariant Feature Extraction
Biomedical image reuse rarely involves a direct pixel-for-pixel duplicate. Duplications frequently include:
* Cropping a sub-region of a larger microscopy field.
* Contrast, brightness, and gamma adjustments.
* Horizontal or vertical flips.
* Discrete rotations ($90^\circ$, $180^\circ$, or arbitrary angles).
* Aspect-ratio distortions to squeeze gel bands into tight column layouts.

Because of these variations, simple perceptual hashing (pHash, dHash) fails. Forensics pipelines combine classical local descriptors with deep self-supervised embeddings.

* **Local Descriptors (SIFT/ORB):** Scale-Invariant Feature Transform (SIFT) detects keypoints robust to scaling and rotation. Gel bands have distinct edges and protein smudges that yield stable keypoint constellations.
* **Self-Supervised Vision Transformers (DINOv2):** Foundation models trained without labels produce dense, patch-level visual tokens. DINOv2 embeddings preserve spatial semantics and cluster similar biological textures (e.g., neuronal stains or Western blot backgrounds) even under heavy re-compression.

### 3. Nearest-Neighbor Retrieval and Spatial Verification
Pairwise $O(N^2)$ comparisons across hundreds of thousands of panel images quickly become computationally intractable. The architecture relies on a two-stage filter:

1. **Approximate Nearest Neighbor (ANN) Search:** Dense embeddings are indexed in FAISS or Milvus using Hierarchical Navigable Small World (HNSW) graphs. A query panel retrieves the top-$K$ candidate matches based on cosine distance in sub-millisecond time.
2. **Geometric Verification via RANSAC:** For every candidate returned by the vector index, the system matches local SIFT keypoints using a FLANN-based matcher. Random Sample Consensus (RANSAC) computes a homography matrix between the two keypoint sets. If a statistically significant number of inlier points align under an affine transformation, the pair is flagged for human review.

---

## Forensic Pipeline Comparison

Automating fraud detection in academic publishing can take several technical paths, ranging from bespoke open-source pipelines to specialized proprietary platforms.

| Evaluation Metric | Custom Feature Matching Pipeline (Handmer / Open CV) | ImageTwin | Proofig |
| :--- | :--- | :--- | :--- |
| **Ease of Use** | Low; requires Python scripting, custom scrapers, and CV tuning | High; web-based GUI with batch drag-and-drop | High; enterprise-focused web dashboard |
| **Performance & Scalability** | Configurable; scales horizontally with local GPUs and vector DBs | Fast; cloud-hosted inference tuned for academic PDFs | Fast; optimized for large-scale institutional audits |
| **Pricing / License** | Open Source / Custom (MIT/Apache tooling) | Commercial SaaS; paid enterprise licensing | Commercial SaaS; per-paper or enterprise pricing |
| **Best Use Case** | Bulk academic mining, independent forensics, custom research | University integrity offices, editorial desks | Journal publishers, peer-review pre-screening |

---

## Practical Implementation: Building a Basic Panel Matcher

The following prototype demonstrates the core matching engine: extracting SIFT keypoints from two suspected Western blot panels and validating geometric alignment using OpenCV and RANSAC.

### Prerequisites

```bash
pip install opencv-contrib-python numpy matplotlib
```

### Verification Script

```python
import cv2
import numpy as np

def verify_image_reuse(image_path_a: str, image_path_b: str, min_match_count: int = 15):
    # Load panels in grayscale
    img1 = cv2.imread(image_path_a, cv2.IMREAD_GRAYSCALE)
    img2 = cv2.imread(image_path_b, cv2.IMREAD_GRAYSCALE)

    if img1 is None or img2 is None:
        raise ValueError("One or both image paths are invalid.")

    # Apply Contrast Limited Adaptive Histogram Equalization (CLAHE)
    # Normalizes lighting variations typical in scanned biological prints
    clahe = cv2.createCLAHE(clipLimit=2.0, tileGridSize=(8, 8))
    img1_proc = clahe.apply(img1)
    img2_proc = clahe.apply(img2)

    # Initialize SIFT detector
    sift = cv2.SIFT_create(nfeatures=2000, contrastThreshold=0.03)

    # Extract keypoints and descriptors
    kp1, des1 = sift.detectAndCompute(img1_proc, None)
    kp2, des2 = sift.detectAndCompute(img2_proc, None)

    if des1 is None or des2 is None:
        return False, "Insufficient features detected."

    # FLANN-based matcher parameters
    FLANN_INDEX_KDTREE = 1
    index_params = dict(algorithm=FLANN_INDEX_KDTREE, trees=5)
    search_params = dict(checks=50)
    flann = cv2.FlannBasedMatcher(index_params, search_params)

    matches = flann.knnMatch(des1, des2, k=2)

    # Lowe's ratio test to filter ambiguous matches
    good_matches = []
    for m, n in matches:
        if m.distance < 0.75 * n.distance:
            good_matches.append(m)

    # Validate spatial structure using RANSAC
    if len(good_matches) >= min_match_count:
        src_pts = np.float32([kp1[m.queryIdx].pt for m in good_matches]).reshape(-1, 1, 2)
        dst_pts = np.float32([kp2[m.trainIdx].pt for m in good_matches]).reshape(-1, 1, 2)

        # Find Homography matrix with RANSAC
        M, mask = cv2.findHomography(src_pts, dst_pts, cv2.RANSAC, 5.0)
        
        if mask is None:
            return False, "RANSAC failed to find transformation matrix."

        inliers = np.sum(mask)
        inlier_ratio = inliers / len(good_matches)

        if inliers >= min_match_count and inlier_ratio > 0.4:
            return True, f"Suspected reuse detected: {inliers} spatial inliers confirmed."
        else:
            return False, f"Matches rejected by RANSAC. Inliers: {inliers}/{len(good_matches)}"
    
    return False, f"Low match count: {len(good_matches)}/{min_match_count}"

if __name__ == "__main__":
    # Example usage:
    # is_duplicate, report = verify_image_reuse("panel_paper1_fig2a.png", "panel_paper2_fig4c.png")
    # print(report)
    pass
```

### Scaling the Workflow
To scale this across thousands of publications:
1. Run a headless worker queue (Celery, Temporal) ingesting open-access XML/PDF dumps from PubMed Central.
2. Store extracted panel crops in S3-compatible object storage.
3. Generate 768-dimensional visual vectors per panel using `dinov2_vitb14`.
4. Run top-50 queries against a FAISS index to find potential source clusters.
5. Trigger the RANSAC keypoint verification script only on candidates crossing a cosine similarity threshold of 0.82.

---

## Limitations & Engineering Trade-offs

While automated detection exposes blatant scientific fraud, building and maintaining these forensic engines involves several technical bottlenecks:

* **High Biological Visual Redundancy:** Western blot bands often resemble plain black ovals on white backgrounds. Control panels (such as $\beta$-actin or GAPDH housekeeping proteins) display minimal morphological variance. Setting feature-matching thresholds too aggressively produces thousands of false positives across unrelated experiments.
* **Lossy Journal Compression:** Academic publishers frequently downsample submitted high-resolution TIFF files into heavily compressed JPEGs embedded in web-viewable PDFs. Severe compression artifacts (ringing, block boundary discontinuities) destroy high-frequency keypoints, reducing the efficacy of SIFT and ORB.
* **Adversarial Splicing:** Splicing a single band into an existing control strip cannot be identified solely by whole-image homography. Detecting localized doctoring requires deep forensic techniques like Error Level Analysis (ELA), Noise Print analysis, or copy-move forgery detection (CMFD) networks, which carry higher computational overhead.
* **Legal and Verification Latency:** Automated code can flag potential anomalies, but algorithmic output alone cannot distinguish between fraudulent duplication, sloppy record-keeping by laboratory assistants, or legitimate re-use of control data explicitly disclosed in figure legends. A human must manually review every match before public disclosure.

---

## Frequently Asked Questions

### Why can't standard perceptual hashing (pHash) detect reused paper images?
Perceptual hashing reduces an entire image down to a 64-bit integer based on low-frequency DCT components. While effective for identifying exact duplicates or resized thumbnails, it fails when an author crops a small subsection of an existing microscope field, flips the panel horizontally, adjusts contrast, or rotates the image. Local feature descriptors (SIFT/ORB) and patch-based embeddings track relative local landmarks regardless of affine transformations.

### How do developers handle multi-panel figures containing separate experiments?
Standard PDF extraction tools export composite figures as single images. Engineers deploy object detection models (such as YOLO or fine-tuned Mask R-CNN) trained on document layout datasets (e.g., PubLayNet) to segment the composite figure into discrete bounding boxes corresponding to individual experiment panels (A, B, C) before running vector indexing.

### What hardware is required to run a scientific image forensics pipeline?
Panel segmentation and SIFT-based RANSAC matching can run entirely on standard multi-core CPUs. However, running dense visual embeddings (like DINOv2 or CLIP) across hundreds of thousands of segmented panels requires GPU acceleration (such as an NVIDIA RTX 4090 or A100) to complete batch inference within a reasonable timeframe. Once vectors are generated, searching through millions of records can be handled in-memory using an optimized FAISS index on a 64GB RAM workstation.

## Related Technical Guides
- [Theta. The first foundation model of neural networks](/posts/theta-the-first-foundation-model-of-neural-networks/)
- [Run iOS 27 as an App on Android](/posts/run-ios-27-as-an-app-on-android/)
- [GitLab pushes a prompt injection to every instance](/posts/gitlab-pushes-a-prompt-injection-to-every-instance/)
- [GPT-6.3 Astra](/posts/gpt-6-3-astra/)

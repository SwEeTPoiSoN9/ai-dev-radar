---
title: "Automating Astronomy: How Claude Helped Discover a Dwarf Planet Candidate"
date: 2026-11-30T01:41:34Z
slug: "claude-and-i-found-a-dwarf-planet-candidate"
description: "How an engineer paired with Claude to process survey data, calculate orbital tracklets, and isolate an outer Solar System dwarf planet candidate."
tags: ["AI", "Open Source", "Developer Tools"]
draft: false
---

Astronomical discovery has historically belonged to specialized consortia running purpose-built HPC clusters or dedicated survey pipelines. When software engineer Joshua Wolk published documentation demonstrating how he used Anthropic's Claude to identify a credible dwarf planet candidate in the outer Solar System, the project caught widespread attention across computational science and engineering forums. 

The achievement does not stem from an AI model acting as an autonomous scientist. Instead, it showcases a pragmatic paradigm: a solo developer using a large language model (LLM) to accelerate scientific software development, write complex astrometry code, debug Keplerian orbital mechanics, and process gigabytes of public astronomical survey data. For developers, this project is a case study in human-AI collaborative research, turning raw public archives into actionable scientific discoveries without a team of postdocs or proprietary algorithms.

---

## Executive Overview

Modern astronomical sky surveys like Pan-STARRS, the Dark Energy Survey (DES), and the Vera C. Rubin Observatory generate petabytes of imaging data. Most trans-Neptunian objects (TNOs) and potential dwarf planets sit dormant in these open-access catalogs, hidden among billions of stars, background galaxies, and sensor artifacts. Unearthing them requires tracklet linking—identifying multiple detections of a moving faint light source across different nights and fitting them to a viable heliocentric orbit.

Wolk approached this challenge by coupling domain-agnostic coding experience with an LLM operating as a specialized pair programmer. Claude assisted in:

1. Formulating the data retrieval pipeline using public survey APIs.
2. Writing and debugging the mathematical models needed to link candidate coordinates across multiple observational epochs.
3. Filtering false positives like instrument noise, asteroids in the main belt, and variable stars.
4. Calculating preliminary orbital parameters (semi-major axis, eccentricity, inclination) to prove the candidate resides well beyond Neptune.

The project demonstrates that modern reasoning models can compress months of specialized pipeline development into days, enabling individual developers to tackle compute-heavy, math-intensive scientific challenges.

---

## Key Technical Features & Architecture

The system that surfaced this candidate is built on a multi-stage pipeline designed to ingest, filter, associate, and verify transient astronomical signals.

```
+-------------------------------------------------------------+
| 1. Public Survey Catalog Ingestion (NOIRLab, DES, Pan-STARRS) |
+-------------------------------------------------------------+
                              |
                              v
+-------------------------------------------------------------+
| 2. Static Source & Artifact Rejection (Cross-match with Gaia) |
+-------------------------------------------------------------+
                              |
                              v
+-------------------------------------------------------------+
| 3. Tracklet Generation (KD-Trees, Linear Motion Fitting)      |
+-------------------------------------------------------------+
                              |
                              v
+-------------------------------------------------------------+
| 4. Orbit Determination Engine (Kepler Solvers, PyEphem)     |
+-------------------------------------------------------------+
                              |
                              v
+-------------------------------------------------------------+
| 5. Candidate Verification & Validation (JPL Horizons, MPC)  |
+-------------------------------------------------------------+
```

### 1. Ingestion and Static Source Rejection
The outer Solar System moves slowly against the backdrop of fixed stars. At distances exceeding 40 Astronomical Units (AU), apparent motion is dominated by Earth's parallax rather than the object's intrinsic velocity. 

* **Catalog Filtering:** The pipeline ingests source tables containing Right Ascension (RA), Declination (Dec), magnitude, and observation timestamps ($t$).
* **Astrometric Subtraction:** Claude guided the implementation of cross-matching routines against the Gaia DR3 catalog. Any source with a stationary counterpart within a 1.0 arcsecond radius was flagged as a background star or stationary artifact and stripped immediately.

### 2. Velocity-Constrained Tracklet Linking
Once stationary sources are discarded, the remaining transient detections must be grouped into "tracklets"—short sequences of observations over single nights or adjacent days that correspond to the same physical body.

* **Motion Bounds:** A TNO at $40\text{--}80\text{ AU}$ exhibits an apparent motion typically constrained between $1.0$ and $4.0$ arcseconds per hour, governed by Earth's orbital reflex motion.
* **Vector Association:** Using Python and spatial indexing structures (`scipy.spatial.KDTree`), the pipeline searches for point pairs $(p_1, p_2)$ whose spatial displacement matches:
  $$\Delta \theta = v_{\text{expected}} \cdot (t_2 - t_1)$$
* Claude assisted in tuning these spatial-temporal trees, catching edge cases where leap seconds, epoch conversions (Julian Date vs. UTC), and non-linear proper motion caused classical kd-tree queries to drop valid candidates.

### 3. Orbit Fitting and Barycentric Mechanics
Linking multi-night tracklets requires fitting observations to a heliocentric Keplerian orbit.

* **Initial Orbit Determination (IOD):** The pipeline employs Gauss's method and the Bernstein-Khushalani algorithm, which solves for an orbit using an approximate plane projection suited for distant trans-Neptunian bodies.
* **Residual Minimization:** Claude was tasked with debugging least-squares regression routines that minimize astrometric residuals:
  $$\chi^2 = \sum \left( \frac{\text{RA}_{\text{obs}} - \text{RA}_{\text{calc}}}{\sigma_{\text{RA}}} \right)^2 + \left( \frac{\text{Dec}_{\text{obs}} - \text{Dec}_{\text{calc}}}{\sigma_{\text{Dec}}} \right)^2$$
* Claude parsed complex numerical failures in `astropy` and custom NumPy implementations, isolating instances where numerical instability in matrix inversions skewed eccentricity values above $1.0$ (hyperbolic escape trajectories).

---

## Architecture Comparison

| Feature / Metric | Claude-Assisted Custom Pipeline | Dedicated Survey Software (e.g., Find_Orb / digest2) | Traditional ML Vision Pipelines (CNNs on FITS) |
| :--- | :--- | :--- | :--- |
| **Ease of Use** | **Moderate:** High-level Python with LLM auto-generating integration boilerplate. | **Difficult:** Rigid CLI interfaces, steep domain-specific learning curve. | **High Complexity:** Requires extensive labeled training datasets and GPU cluster management. |
| **Throughput / Performance** | **High:** Tailored precisely to specific coordinate zones and catalog subsets. | **Very High:** Optimized C/Fortran routines engineered for extreme throughput. | **Moderate to Low:** Heavy compute required to run inference over raw pixel matrices. |
| **Pricing / License** | Open Source (Python/Astropy) + API credits ($10–$50). | Free / Open Source (GPL/Public Domain). | Open Source frameworks, but high GPU compute costs. |
| **Best Use Case** | Bespoke hypotheses, custom parameter testing, small-team pipelines. | Official Minor Planet Center (MPC) batch catalog submission. | Extracting low SNR detections directly from raw image pixels. |

---

## Practical Implementation: Building an Astrometric Filter

Developers can replicate the foundational logic of this pipeline using Python, `astropy`, and `scipy`. The following example demonstrates how to build an early-stage filter that computes the apparent angular velocity of linked detection pairs to isolate distant TNO candidates from main-belt asteroids.

```python
import numpy as np
from astropy.time import Time
from astropy.coordinates import SkyCoord
import astropy.units as u
from scipy.spatial import KDTree

def find_tno_tracklets(ra_deg, dec_deg, mjd_times, max_velocity_arcsec_hr=4.0):
    """
    Filters catalog detections for pairs that conform to outer solar system velocities.
    TNO apparent motion is typically < 4.0 arcsec/hour.
    """
    # Convert equatorial coordinates to Cartesian representation on a unit sphere
    coords = SkyCoord(ra=ra_deg * u.deg, dec=dec_deg * u.deg)
    cartesian_points = coords.cartesian.xyz.value.T
    
    tree = KDTree(cartesian_points)
    candidates = []
    
    # Radians corresponding to maximum motion over a 24-hour baseline
    max_search_radius_rad = np.radians((max_velocity_arcsec_hr * 24.0) / 3600.0)
    
    for i, point in enumerate(cartesian_points):
        # Query neighbors within maximum geometric displacement
        neighbors = tree.query_ball_point(point, r=max_search_radius_rad)
        
        for j in neighbors:
            if i >= j:
                continue
            
            dt = abs(mjd_times[i] - mjd_times[j]) * 24.0  # Hours
            if dt < 1.0 or dt > 48.0:
                # Exclude simultaneous detections or baseline gaps > 2 days
                continue
            
            sep = coords[i].separation(coords[j]).arcsecond
            apparent_velocity = sep / dt  # arcsec per hour
            
            # TNOs move slowly (1-4 arcsec/hr); Main-Belt Asteroids move much faster (>15 arcsec/hr)
            if 0.5 <= apparent_velocity <= max_velocity_arcsec_hr:
                candidates.append({
                    "idx1": i,
                    "idx2": j,
                    "dt_hours": dt,
                    "separation_arcsec": sep,
                    "velocity_arcsec_hr": apparent_velocity
                })
                
    return candidates
```

### Integrating an LLM into the Numerical Workflow

To apply an LLM effectively in this pipeline, avoid passing raw tabular catalog data into the prompt context. Instead, use Claude to design verification suites:

1. **Ephemeris Validation:** Prompt Claude to write test harnesses using `astroquery.jplhorizons` to verify that your velocity filters properly accept known TNOs (e.g., Sedna, Makemake) while rejecting near-Earth objects.
2. **Matrix Debugging:** When orbit fitting generates non-converging matrices, feed the condition numbers and covariance formulations to the model to identify ill-conditioned parameterizations.

---

## Limitations and Trade-offs

While the project demonstrates significant capability, computational astronomy via LLM orchestration carries clear engineering trade-offs:

* **Stochastic Guidance on Deterministic Math:** LLMs struggle with direct numerical precision. If an engineer asks an LLM to compute an orbit directly in-context, it will fail or introduce hallucinations. The LLM must be used strictly as a code generator and pipeline architect, with the actual execution delegated to deterministic numerical libraries like NumPy, SciPy, and Astropy.
* **Astrometric Precision Thresholds:** Dwarf planet discovery requires sub-arcsecond astrometric precision. Minor errors in converting between topocentric (observer-centric) and barycentric coordinates can turn a bound, highly eccentric orbit into a spuriously unbound hyperbolic track.
* **Observational Follow-up Bottlenecks:** Software identification is only step one. A dwarf planet candidate remains just a *candidate* until it receives independent recovery observations from ground- or space-based telescopes to secure its orbital arc. Without telescope time, automated detections risk languishing without formal Minor Planet Center designation.

---

## Frequently Asked Questions (FAQ)

### Did Claude discover the dwarf planet candidate autonomously?
No. Claude acted as an advanced pair programmer. The human engineer directed the research strategy, handled data extraction, executed the code, and validated the astronomical models. Claude accelerated the software engineering work: writing pipeline code, debugging orbital physics libraries, and resolving spatial association bugs.

### How do scientists confirm if this candidate is genuinely a dwarf planet?
Confirmation requires multi-epoch observational recovery. Astronomers point ground-based telescopes at the coordinates predicted by the candidate's calculated orbital parameters. If the object appears at the expected positions and matches the predicted brightness and motion vector across an extended observational baseline (often spanning years), the Minor Planet Center formally catalogs the body and assigns an official designation.

### What stack is best for developers building similar scientific workflows?
The standard scientific Python stack remains the most reliable foundation: `astropy` for celestial coordinate systems and FITS I/O, `scipy` and `numpy` for spatial indexing and orbital least-squares fits, `astroquery` for API-driven catalog access, and modern LLM APIs (such as Claude 3.5 Sonnet) used via tool-calling to write, unit-test, and debug the numerical components.

## Related Technical Guides
- [Google's DeepCrossAttention achieves comparable model quality up to 3x faster](/posts/google-s-deepcrossattention-achieves-comparable-model-quality-up-/)
- [Farewell](/posts/farewell/)
- [PocketBase has moved off GitHub](/posts/pocketbase-has-moved-off-github/)
- [Google Antigravity ACP using "custom-agent" consumes 4x quota per token](/posts/google-antigravity-acp-using-custom-agent-consumes-4x-quota-per-t/)

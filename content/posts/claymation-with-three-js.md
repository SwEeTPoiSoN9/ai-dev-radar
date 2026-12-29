---
title: "Claymation with Three.js: Simulating Tactile Stop-Motion in WebGL"
date: 2026-12-29T02:40:17Z
slug: "claymation-with-three-js"
description: "Explore how fournarin's Claymation project achieves tactile stop-motion aesthetics in Three.js using frame stepping, custom shaders, and normal noise."
tags: ["AI", "Open Source", "Developer Tools"]
draft: false
---

Computer graphics on the web has spent the last decade chasing hyper-realism. Physically Based Rendering (PBR), hardware-accelerated ray tracing, and compute-shader post-processing have made web browsers capable of rendering hyper-clean, metallic, and glossy virtual worlds. Yet, this pursuit often leads to sterile, uniform visuals. 

The open-source repository **claymation** by developer Fournier (`fournarin/claymation`) approaches 3D web aesthetics from an entirely different angle. The project replicates the tactile, handcrafted imperfections of physical stop-motion animation using Three.js and custom GLSL shaders. Rather than trying to smooth every frame to a pristine 60 or 120 FPS, the project intentionally introduces temporal stepping, surface irregularities, micro-jitter, and plasticine-style light scatter.

With hundreds of GitHub stars and active discussions across creative coding forums, graphics engineers and creative technologists are dissecting the project's source code to understand how traditional stop-motion techniques translate into a real-time WebGL pipeline.

---

## Technical Architecture & Core Mechanisms

Achieving a genuine claymation effect requires more than just applying a clay-colored texture to a mesh. The aesthetic relies on sensory deception: tricking the human brain into interpreting a digital asset as a real, physical object molded by human hands under a miniature camera setup. The project achieves this through four primary architectural layers.

### 1. Temporal Quantization (Simulating the "Twos")

In classical stop-motion cinematography, animators expose two frames per movement rather than shooting on "ones" (a new pose every frame). This results in an effective frame rate of 12 FPS within a standard 24 FPS film.

Running a WebGL canvas at 12 FPS globally creates stuttering camera movements and poor scroll response. Fournier’s solution decouples the scene's rendering pipeline from its transformation pipeline:

* **Camera & Viewport Loop:** Continues rendering at full hardware refresh rates (60–120 Hz) to maintain responsive user interaction and silky camera panning.
* **Transform Clock (`StepTicker`):** A custom clock updates mesh positions, bone rotations, and vertex morphs only at discrete intervals (typically 10 to 14 ticks per second). 
* **State Latching:** Model transforms are clamped to snap values without linear interpolation between ticks. This reproduces the characteristic "chunky" movement of hand-adjusted armatures.

### 2. Plasticine Surface Shading and Light Diffusion

Real clay is translucent. Light penetrates the surface, scatters internally, and exits at neighboring points. Standard Lambert or basic Cook-Torrance PBR models render clay as either brittle chalk or shiny plastic.

The project modifies standard Three.js materials with custom chunks or overrides:

* **Subsurface Scattering (SSS) Approximation:** The shader implements a wrapped diffuse lighting model. By biasing the dot product between the surface normal and the light vector ($N \cdot L$), light bleeds past the terminator line, softening harsh shadow edges.
* **High-Roughness Microfacet Specularity:** Specular highlights are broadened and heavily attenuated to replicate the greasy, oily sheen left by mineral oils in modeling clay.
* **Ambient Occlusion on Creases:** Deep cavities receive exaggerated self-shadowing to mimic the ambient light absorption found inside small-scale miniature sets.

```
Standard PBR:   [Hard Terminator] -> Sharp transition from light to dark
Clay Shading:   [Wrapped Diffuse] -> Soft, translucent wrap past the terminator
```

### 3. Procedural "Boil" and Fingerprint Normal Injection

Stop-motion puppets are handled repeatedly by animators between frames, causing microscopic changes to the surface: thumbprints appear, dust settles, and clay softens. In animation, this unintended surface flickering is known as "surface boil."

The architecture introduces surface boil procedurally inside the vertex and fragment stages:

* **Quantized Vertex Jitter:** A low-frequency 3D simplex noise function perturbs vertex positions along their normals. Crucially, the random seed for this noise only updates on the stepped frame clock, preventing the mesh from looking like gelatin or liquid.
* **Triplanar Fingerprint Mapping:** A seamless fingerprint normal map is projected onto meshes using world-space triplanar mapping. This avoids UV stretching on organic characters.
* **Temporal Noise Modulation:** The rotation and offset of the normal map slightly shift with every step-frame, simulating an animator inadvertently remolding the surface between takes.

### 4. Macro Camera Optics and Depth of Field

Real claymation is inherently macro photography. Because puppets are typically only a few inches tall, physical camera lenses produce a shallow depth of field, subtle chromatic aberration, and tilt-shift perspective.

The Three.js scene applies a targeted post-processing stack:
* **Bokeh Passes:** A tight depth-of-field kernel keeps the subject's focal point sharp while blurring immediate foregrounds and backgrounds.
* **Vignetting and Chromatic Aberration:** Slight color channel separation toward the edges of the canvas simulates vintage, wide-aperture miniature lenses.

---

## Comparison: WebGL Claymation vs. Alternative Pipelines

Building non-photorealistic, tactile graphics can be tackled at different stages of the development cycle. Below is a comparison between Fournier’s real-time Three.js approach and existing alternatives.

| Feature / Metric | Fournier Claymation (Three.js) | Baked Alembic/glTF (Blender) | Screen-Space Post-Shaders |
| :--- | :--- | :--- | :--- |
| **Ease of Implementation** | Moderate; requires integrating shader patches and clock quantizers. | Difficult; heavy export pipelines and large asset payloads. | Easy; single full-screen canvas shader applied over standard 3D. |
| **Runtime Performance** | High; runs procedural mathematics on the GPU without memory bloat. | Low; requires downloading large frame-by-frame vertex caches. | Very High; minimal overhead, but visually flat. |
| **Interactivity** | Dynamic; models can react to physics, cursors, and game logic. | Static; pre-rendered, rigid playback sequences. | Dynamic, but lacks localized object awareness. |
| **Asset Size** | Tiny; standard low-to-mid poly assets plus procedural code. | Massive; multiple megabytes of geometry cache per animation. | Negligible; uses existing assets. |
| **License / Cost** | Open Source (MIT) | Free software (Blender), but higher hosting/CDN costs. | Varies by shader library. |
| **Best Use Case** | Interactive web experiences, 3D web games, UI hero assets. | Fixed marketing visuals, short looping hero animations. | Rapid prototyping, global stylization of existing scenes. |

---

## Practical Implementation: Building a Clay Stop-Motion Rig

Implementing this visual style within an existing Three.js project involves two main components: a discretized animation loop and a custom shader material.

### Step 1: Implementing the Quantized Clock

First, create a ticker that throttles animation updates while leaving the render loop unlocked:

```javascript
import * as THREE from 'three';

class StopMotionClock {
  constructor(fps = 12) {
    this.interval = 1 / fps;
    this.accumulator = 0;
    this.steppedDelta = 0;
    this.frameIndex = 0;
  }

  update(rawDelta) {
    this.accumulator += rawDelta;
    if (this.accumulator >= this.interval) {
      this.steppedDelta = this.accumulator;
      this.accumulator %= this.interval;
      this.frameIndex++;
      return true; // Trigger animation frame update
    }
    return false;
  }
}

export default StopMotionClock;
```

### Step 2: Injecting the Clay Shading Logic

Using Three.js's `onBeforeCompile`, you can modify an existing `MeshStandardMaterial` to add subsurface scattering approximations and stepped surface jitter:

```javascript
const clayMaterial = new THREE.MeshStandardMaterial({
  color: 0xd96b43,
  roughness: 0.85,
  metalness: 0.05,
});

clayMaterial.onBeforeCompile = (shader) => {
  shader.uniforms.uFrame = { value: 0 };
  shader.uniforms.uNoiseScale = { value: 0.02 };

  // Inject custom vertex displacement for surface boil
  shader.vertexShader = shader.vertexShader.replace(
    '#include <begin_vertex>',
    `
    #include <begin_vertex>
    // Quantized discrete surface displacement
    float boil = sin(transformed.x * 20.0 + float(uFrame)) * 
                 cos(transformed.y * 20.0 + float(uFrame)) * uNoiseScale;
    transformed += normal * boil;
    `
  );

  clayMaterial.userData.shader = shader;
};
```

### Step 3: Wiring the Animation Loop

Finally, tie the mesh updates and shader uniforms to the quantized tick:

```javascript
const clock = new THREE.Clock();
const stopMotionTicker = new StopMotionClock(12); // 12 FPS

function animate() {
  requestAnimationFrame(animate);

  const delta = clock.getDelta();
  const shouldStep = stopMotionTicker.update(delta);

  if (shouldStep) {
    // Update mesh animations, bone transforms, or procedural physics here
    characterMesh.rotation.y += 0.05;

    // Advance noise step for surface boil
    if (clayMaterial.userData.shader) {
      clayMaterial.userData.shader.uniforms.uFrame.value = stopMotionTicker.frameIndex;
    }
  }

  // Render executes at full display refresh rate (e.g. 60/120 FPS)
  renderer.render(scene, camera);
}

animate();
```

---

## Limitations & Trade-offs

While the project delivers a compelling aesthetic, adopting it introduces several technical constraints that need to be managed carefully.

* **Geometry Density Requirements:** Procedural surface boil requires sufficient geometric subdivision to deform cleanly. Low-poly meshes will exhibit angular, jarring distortions rather than organic plasticine fluctuations unless combined with normal map displacement.
* **Draw Call & Shader Complexity Overhead:** Customizing materials via `onBeforeCompile` or custom WebGL materials can bypass Three.js’s built-in shader batching optimizations. Scenes with dozens of unique clay characters may experience elevated draw call counts.
* **Mobile Thermal Throttling:** Applying real-time multi-octave 3D noise calculations in the vertex stage, alongside post-processed depth-of-field passes, places a sustained load on mobile GPUs. High-density mobile screens may need downsampled render targets to maintain acceptable battery consumption and frame rates.
* **Interactivity Disconnect:** If dynamic physics (e.g., rigid body simulations) are constrained to 12 FPS, collision responsiveness can feel sluggish to the user. Balancing stepped animation with real-time responsive UI requires clear separation between interactive objects and background characters.

---

## Frequently Asked Questions (FAQ)

### Does this technique impact scrolling performance on websites?
No, provided the scene decoupled loops properly. The camera and Three.js canvas should continue rendering at 60 FPS (or the monitor's native refresh rate). Only the internal model transforms and vertex displacements are throttled to 12 FPS.

### Can I import standard glTF/FBX animations with this method?
Yes. When using a `THREE.AnimationMixer`, you can manually advance the mixer using the stepped delta time provided by the custom stop-motion clock instead of passing the raw rendering delta. This will snap pre-rigged character animations into a stop-motion cadence automatically.

### Is custom GLSL required, or can this be done using pure Three.js materials?
You can achieve a basic stop-motion effect simply by throttling your animation mixer's updates to 12 FPS with standard PBR materials. However, achieving genuine plasticine materiality—specifically the temporal surface boil, fingerprint distribution, and subsurface light wrapping—requires custom GLSL vertex and fragment modifications.

## Related Technical Guides
- [Dav1d 1.6.0 Concorde](/posts/dav1d-1-6-0-concorde/)
- [New Collision Attacks on SHA-512 (37- and 38-step practical collisions)](/posts/new-collision-attacks-on-sha-512-37-and-38-step-practical-collisi/)
- [Pulling Up the Ladder, Locking Down the Future](/posts/pulling-up-the-ladder-locking-down-the-future/)
- [Writing Leads to Thinking](/posts/writing-leads-to-thinking/)

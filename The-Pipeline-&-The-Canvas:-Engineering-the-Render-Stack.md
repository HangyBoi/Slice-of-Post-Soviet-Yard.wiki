> **[INSERT GIF HERE: A sweeping shot of the scene, transitioning from "Unlit/Raw" view to the fully rendered "Post-Soviet" aesthetic to demonstrate the pipeline's impact]**

## 1. Introduction: The Digital Lens
In photography, the final image is rarely just what the sensor captures; it is the result of lenses, filters, and exposure settings working in unison. For *Slice of Post-Soviet Yard*, I approached Unity's **Universal Render Pipeline (URP)** with the same mindset. 

This project is not merely a collection of assets placed in a scene; it is a custom rendering stack designed to emulate the "crunchy," nostalgic atmosphere of the PSX era while maintaining modern lighting capabilities. This page details the system architecture, the Render Features used, and the engineering challenges solved to make the scene cohesive.

---

## 2. The Terrain Blending Architecture

### The Problem: Grounding the Geometry
A common issue in stylized rendering is the "cutout" effect, where grass meshes look like they are floating on top of the terrain rather than growing *out* of it. To solve this, the grass needs to inherit the color data of the terrain beneath it.

### The Pivot: Optimization vs. Complexity
My initial approach was to engineer a "pure" shader solution using the terrain's **Splat Map**.
* **The Idea:** Use a C# script to pass Splat Map data and texture arrays to the grass shader, calculating blend weights per blade.
* **The Failure:** This proved incredibly fragile. Managing texture arrays and manual UV calculations for splat weights resulted in an over-engineered, error-prone system.

### The Solution: The "Satellite" Camera
I pivoted to a pragmatic, robust solution using an **Orthographic Camera** and **Render Textures (RT)**.

1.  **The Setup:** A secondary Orthographic Camera is positioned high above the terrain, looking straight down.
2.  **Culling:** This camera's culling mask is set to render *only* the Terrain layer, ignoring trees, buildings, and the grass itself.
3.  **The Binding:** The camera outputs to a **Render Texture**, which provides a real-time, top-down color map of the ground.
4.  **The Shader:** The grass shader converts its World Position to UV space and samples this texture to blend its base color with the ground.

> **[INSERT IMAGE/GIF HERE: A split view. Left side: The Top-Down Orthographic Camera view (The Render Texture). Right side: The Grass Shader blending seamlessly with the terrain using that texture]**

---

## 3. The Fullscreen Renderer Features (The Retro Stack)

To achieve the PSX aesthetic (Pixelation, Dithering, Quantization), I avoided standard Post-Processing Volumes in favor of **Fullscreen Renderer Features**. This allows for a global manipulation of the **URP Sample Buffer** before it reaches the screen.

### The Architecture
The Retro effect acts as a global filter, implemented via a custom Render Feature that injects a shader pass into the pipeline. This pass manipulates the UV coordinates of the screen buffer to simulate lower resolutions without changing the actual window size.

* **Input:** The fully rendered scene (URP Sample Buffer).
* **Process:** Downsampling UVs -> Bayer Matrix Dithering -> Color Quantization -> Palette Swapping.
* **Output:** A stylistic reinterpretation of the frame.

> **[INSERT GIF HERE: A toggle comparison. Toggle ON: The scene with Pixelation/Dithering/Quantization. Toggle OFF: The high-res modern render. Show this happening in real-time]**

---

## 4. The Injection Point Challenge: Fog vs. Transparency

One of the most significant engineering hurdles was the interaction between the **Global Fog** and **Transparent Objects** (specifically the water).

### The Conflict
* [cite_start]**Unity Built-in Fog:** Did not affect the Skybox, creating a jarring disconnect between the foggy geometry and the clear sky[cite: 460].
* **Custom Renderer Feature (Default):** When I implemented custom fog as a Fullscreen feature, the default injection point in URP is `Before Rendering Transparents`.
* **The Result:** The fog was applied to the opaque geometry (buildings, terrain), but the transparent water was rendered *after* the fog pass. [cite_start]This made the water look mistakenly clear and "on top" of the fog[cite: 496].

### The Fix: Pipeline Re-ordering
The solution was found in the URP Renderer Data asset. By changing the **Injection Point** of the Fog Renderer Feature:

* **From:** `Before Rendering Transparents`
* **To:** `Before Rendering Post Processing`.

This forces the pipeline to render the Opaque Geometry -> Skybox -> Transparent Water -> **THEN apply the Fog Pass**. This ensures the water and skybox are correctly obscured by the atmosphere, unifying the scene.

> **[INSERT GIF HERE: "The Injection Point Fix." Frame 1: Incorrect rendering (Water looks clear/weird, sitting on top of fog). Frame 2: Correct rendering (Water is properly integrated into the foggy atmosphere)]**

---
*Next Page: Diving into the vertex math and shader logic of the geometry.*
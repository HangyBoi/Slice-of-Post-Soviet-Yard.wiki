![Movie_Slice-of-Post-Soviet-Yard_Effects_Video_005-ezgif com-optimize](https://github.com/user-attachments/assets/08d14050-2639-466f-aeb5-b450ccb25925)

*The Lens defines the era.*

## 1. Introduction
If the geometry is the "Subject," this page defines the "Camera." To achieve the Post-Soviet PSX aesthetic, I built a custom rendering stack using **Fullscreen Renderer Features**. This section covers the Fog, the Retro Filter, and the pipeline engineering required to make them work together.

---

## 2. Advanced Atmospheric Fog
Standard Unity fog is functional but limited—it applies a uniform blanket based on distance and, crucially, often fails to blend correctly with the Skybox. To achieve a true sense of depth and "thick" atmosphere, I engineered a custom **Fullscreen Fog Shader**.

![image14](https://github.com/user-attachments/assets/7b3a8ca4-9878-4e55-a3b1-f6f6cdfa805d)

*For with added Distance, Height and Horizon Fade settings, Color Gradient. Fog settings were controlled during presentation.*

### The Three-Axis Control
Unlike standard linear fog, this shader calculates density based on three distinct factors combined via `Lerp` and `Multiply` nodes:

1.  **Distance Fade:** Standard depth-based falloff.
2.  **Height Fade:** Fog density is calculated based on the World Position Y-axis. This allows the fog to "settle" low to the ground (like morning mist) or rise high to obscure the tops of the Soviet apartment blocks.
3.  **Horizon Fade:** Using the **View Direction**, the fog becomes denser towards the horizon line. This is critical for seamless integration with the skybox, simulating atmospheric scattering at grazing angles.

### The Color Gradient
Instead of a single flat color, the shader samples a **Color Gradient**. This allows the fog to shift hues based on distance or height—for example, appearing bluish-grey nearby but shifting to a warmer pollution-haze near the horizon.

<img alt="image56" src="https://github.com/user-attachments/assets/f497478e-e131-45c4-9a2d-b9ffd3700d09" />

*A visual breakdown of the Fog Shader Graph, highlighting the "Height Fade" and "Horizon Fade" node groups.*

---

### The Injection Point Challenge: Fog vs. Transparency

One of the most significant engineering hurdles was the interaction between the **Global Fog** and **Transparent Objects** (specifically the water).

### The Conflict
* **Unity Built-in Fog:** Did not affect the Skybox, creating a jarring disconnect between the foggy geometry and the clear sky.
* **Custom Renderer Feature (Default):** When I implemented custom fog as a Fullscreen feature, the default injection point in URP is `Before Rendering Transparents`.
* **The Result:** The fog was applied to the opaque geometry (buildings, terrain), but the transparent water was rendered *after* the fog pass. This made the water look mistakenly clear and "on top" of the fog.

### The Fix: Pipeline Re-ordering
The solution was found in the URP Renderer Data asset. By changing the **Injection Point** of the Fog Renderer Feature:

* **From:** `Before Rendering Transparents`
* **To:** `Before Rendering Post Processing`.

This forces the pipeline to render the Opaque Geometry -> Skybox -> Transparent Water -> **THEN apply the Fog Pass**. This ensures the water and skybox are correctly obscured by the atmosphere, unifying the scene.

![Fog_Bug](https://github.com/user-attachments/assets/a846fa95-29b5-4e3c-ab56-f745d6007730)

*Before: Incorrect rendering (Water looks clear/weird, sitting on top of fog). After: Correct rendering (Water is properly integrated into the foggy atmosphere)*

---

## 3. The Retro Stack (PSX Simulation)

To emulate the PlayStation 1 era, I avoided standard Post-Processing volumes in favor of a custom chain of effects applied to the **URP Sample Buffer**.

* **Input:** The fully rendered scene (URP Sample Buffer).
* **Process:** Downsampling UVs -> Bayer Matrix Dithering -> Color Quantization -> Palette Swapping.
* **Output:** A stylistic reinterpretation of the frame.

![Movie_Slice-of-Post-Soviet-Yard_Effect_Video_001-ezgif com-optimize](https://github.com/user-attachments/assets/e47f67aa-c16f-4d41-982d-dbc5067a66b7)

*Showcase of the Custom Renderer Features capabilities - watch it!*

### Stage 1: Pixelation (Downsampling)
I manipulated the UV coordinates of the screen buffer. By dividing the screen dimensions by a `Pixelation Factor` and using `Floor` to snap coordinates, I simulate a lower resolution without resizing the actual window.

### Stage 2: Dithering (Bayer Matrix)
To simulate a limited color depth, I implemented ordered dithering.
* **Technique:** The shader samples a **Bayer Matrix** texture tiled across the screen.
* **Logic:** It compares the pixel's brightness (Value) against the matrix pattern. This "noise" acts as a threshold, tricking the eye into seeing smooth gradients where there are actually few colors.

### Stage 3: Palette Swapping (Color Grading)
The final step is an extreme form of color grading.
* **Process:** The image is converted to Grayscale using custom channel weights.
* **Lookup:** This grayscale value is used as a UV coordinate to sample a **Lookup Table (LUT)**.
* **Result:** This allows for instant stylistic shifts—from a "Standard" look to a "Thermal" or "Matrix" palette—completely remapping the scene's mood.

![Movie_Slice-of-Post-Soviet-Yard_Palette_Video_001-ezgif com-optimize](https://github.com/user-attachments/assets/536c1f19-2912-4c6e-b6c0-89cea2a5e8c0)

*Same angle, but different moods through color palettes changes in real-time.*

---
*Next Page: [Scene Assembly](./C_Scene_Assembly.md)*
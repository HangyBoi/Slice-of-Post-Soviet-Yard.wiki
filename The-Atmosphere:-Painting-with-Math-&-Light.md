> **[INSERT GIF HERE: A timelapse transition showing the scene shifting from the harsh "Daytime" lighting setup to the moody "Nighttime/Evening" setup, highlighting the change in fog color and artificial lights.]**

## 1. Introduction: The Photographer's Eye
With the pipeline established and the geometry reactive, the final layer of the project was purely atmospheric. [cite_start]Drawing from my background in photography [cite: 17-18], I treated the scene composition not as a level designer, but as a lighting artist. The goal was to move beyond "realistic" rendering into a specific, nostalgic mood using custom fog, palette swapping, and strategic lighting.

---

## 2. Advanced Atmospheric Fog
[cite_start]Standard Unity fog is functional but limited—it applies a uniform blanket based on distance and, crucially, often fails to blend correctly with the Skybox[cite: 460]. To achieve a true sense of depth and "thick" atmosphere, I engineered a custom **Fullscreen Fog Shader**.

### The Three-Axis Control
Unlike standard linear fog, this shader calculates density based on three distinct factors combined via `Lerp` and `Multiply` nodes:

1.  [cite_start]**Distance Fade:** Standard depth-based falloff[cite: 466].
2.  **Height Fade:** Fog density is calculated based on the World Position Y-axis. [cite_start]This allows the fog to "settle" low to the ground (like morning mist) or rise high to obscure the tops of the Soviet apartment blocks[cite: 480].
3.  **Horizon Fade:** Using the **View Direction**, the fog becomes denser towards the horizon line. [cite_start]This is critical for seamless integration with the skybox, simulating atmospheric scattering at grazing angles[cite: 481].

### The Color Gradient
Instead of a single flat color, the shader samples a **Color Gradient**. [cite_start]This allows the fog to shift hues based on distance or height—for example, appearing bluish-grey nearby but shifting to a warmer pollution-haze near the horizon[cite: 485].

> **[INSERT DIAGRAM HERE: A visual breakdown of the Fog Shader Graph, highlighting the "Height Fade" and "Horizon Fade" node groups.]**

---

## 3. Lighting Strategy: Day vs. Night
Lighting was treated as a narrative element. I created two distinct lighting scenarios to test the versatility of the shaders.

* **Global Illumination:** A primary Directional Light acts as the sun/moon.
* [cite_start]**Artificial "Pockets":** For the night scene, I relied on **Spot** and **Point Lights** to create high-contrast pockets of interest—car headlights illuminating the fog, and warm streetlamps casting glows on the wet asphalt[cite: 670].
* [cite_start]**Ambient Occlusion:** A screen-space Ambient Occlusion (SSAO) pass was added to ground the objects, darkening corners and crevices that the sunlight couldn't reach, which is essential for the "gritty" post-soviet aesthetic[cite: 671].

---

## 4. The Retro Palette (Color Grading)
While the Pixelation and Dithering (covered in Page 1) handled the *texture* of the image, the **Palette Swap** feature handled the *tone*.

This optional stage of the Retro Render Feature acts as an extreme form of Color Grading.
* [cite_start]**Technique:** The rendered frame is converted to Grayscale using custom channel weights [cite: 590-591].
* [cite_start]**Lookup:** This grayscale value is used as a UV coordinate to sample a **Lookup Table (LUT)** texture[cite: 593].
* **Result:** This allows for instantaneous, dramatic stylistic shifts—from a realistic color scheme to a 4-color "GameBoy" style or a high-contrast "Thermal" look—without changing any assets in the scene.

> **[INSERT IMAGE HERE: A showcase of the same camera angle rendered with 3 different Palette LUTs: Standard, "Matrix Green," and "Thermal Red."]**

---

## 5. Performance & Optimization Notes
Creating a dense, foliage-heavy scene with custom fullscreen effects required a mindful approach to performance.

* **Grass Instantiation:** The grass system utilizes Unity's Terrain Detail system, which leverages GPU instancing to render thousands of blades efficiently. [cite_start]Density and draw distance were carefully tuned via Terrain settings[cite: 349].
* **Render Texture Management:** The "Satellite" camera for terrain blending creates an additional render overhead. [cite_start]To minimize this, the camera is Orthographic (simpler projection) and creates a single texture that is sampled cheaply by thousands of grass instances [cite: 334-336].
* **Fullscreen Costs:** While Fullscreen Renderer Features are powerful, they process every pixel on the screen. The "Retro" effect combines multiple heavy operations (Dithering, Quantization). [cite_start]To maintain framerates, logic was grouped, and `Branch` nodes were used to toggle expensive features (like Palette Swapping) off when not required[cite: 594].

---
*Return to [README](../README.md)*
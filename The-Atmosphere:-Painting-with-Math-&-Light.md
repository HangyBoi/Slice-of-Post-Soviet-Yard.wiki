![5video-ezgif com-optimize](https://github.com/user-attachments/assets/fa853011-983f-488d-a564-ed50d98dd920)

*Day-Night Cycle changing the mood of the Post-Soviet Yard*

## 1. Introduction: The Photographer's Eye
With the pipeline established and the geometry reactive, the final layer of the project was purely atmospheric. Drawing from my background in photography, I treated the scene composition not as a level designer, but as a lighting artist. The goal was to move beyond "realistic" rendering into a specific, nostalgic mood using custom fog, palette swapping, and strategic lighting.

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

## 3. Lighting Strategy: Day vs. Night
Lighting was treated as a narrative element. I created two distinct lighting scenarios to test the versatility of the shaders.

* **Global Illumination:** A primary Directional Light acts as the sun/moon.
* **Artificial "Pockets":** For the night scene, I relied on **Spot** and **Point Lights** to create high-contrast pockets of interest—car headlights illuminating the fog, and warm streetlamps casting glows on the asphalt.
* **Ambient Occlusion:** A screen-space Ambient Occlusion (SSAO) pass was added to ground the objects, darkening corners and crevices that the sunlight couldn't reach, which is essential for the "gritty" post-soviet aesthetic.

---

## 4. The Retro Palette (Color Grading)
While the Pixelation and Dithering (covered in Page 1) handled the *texture* of the image, the **Palette Swap** feature handled the *tone*.

This optional stage of the Retro Render Feature acts as an extreme form of Color Grading.
* **Technique:** The rendered frame is converted to Grayscale using custom channel weights.
* **Lookup:** This grayscale value is used as a UV coordinate to sample a **Lookup Table (LUT)** texture.
* **Result:** This allows for instantaneous, dramatic stylistic shifts—from a realistic color scheme to a 4-color "GameBoy" style or a high-contrast "Thermal" look — without changing any assets in the scene.

![Movie_Slice-of-Post-Soviet-Yard_Palette_Video_001-ezgif com-optimize](https://github.com/user-attachments/assets/536c1f19-2912-4c6e-b6c0-89cea2a5e8c0)

*Same angle, but different moods through color palettes changes in real-time.*

---

## 5. Performance & Optimization Notes
Creating a dense, foliage-heavy scene with custom fullscreen effects required a mindful approach to performance.

* **Grass Instantiation:** The grass system utilizes Unity's Terrain Detail system, which leverages GPU instancing to render thousands of blades efficiently. Density and draw distance were carefully tuned via Terrain settings.
* **Render Texture Management:** The "Satellite" camera for terrain blending creates an additional render overhead. To minimize this, the camera is Orthographic (simpler projection) and creates a single texture that is sampled cheaply by thousands of grass instances.
* **Fullscreen Costs:** While Fullscreen Renderer Features are powerful, they process every pixel on the screen. The "Retro" effect combines multiple heavy operations (Dithering, Quantization). To maintain framerates, logic was grouped, and `Branch` nodes were used to toggle expensive features (like Palette Swapping) off when not required.

---
*Return to [README](../README.md)*
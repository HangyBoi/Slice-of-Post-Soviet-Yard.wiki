![Movie_Slice-of-Post-Soviet-Yard_Ortographic_Video_003-ezgif com-optimize (1)](https://github.com/user-attachments/assets/ee693a11-6919-4752-916d-ed49e5998f30)

## 1. Introduction
With the Shaders (Page A) and the Pipeline (Page B) established, the final phase was Art Direction. Drawing from my photography background, I approached the scene assembly as a study in light, composition, and atmosphere.

---

## 2. Composition & Mood
The environment is designed to evoke a specific "Post-Soviet" nostalgia.
* **Asset Selection:** I sourced specific assets to reinforce the narrative—Khrushchevka buildings, rusted playgrounds, and overgrown vegetation.
* **Placement:** The scene uses "Iterative Detailing." I placed large architectural blockers first to define the skyline, then layered in medium props (fences, cars), and finally cluttered the ground with decals and debris to break up tiling textures.

![image44](https://github.com/user-attachments/assets/1af552ac-09b5-45b3-981c-d34536b068d8)

---

## 3. Lighting Strategy
I utilized lighting to create "pockets of atmosphere," moving away from a flat, uniformly lit scene.

* **Directional Light:** Acts as the primary mood setter (Sun/Moon).
* **Point & Spot Lights:** Used to highlight specific details, such as the warm glow of a streetlamp against the cold fog, or car headlights cutting through the mist.
* **Ambient Occlusion:** A screen-space AO pass was critical for grounding objects, adding grime to corners and crevices that sunlight couldn't reach.

![gif (3)](https://github.com/user-attachments/assets/5779724a-e50d-4c3d-a5cf-6d8bd95ae33e)

---

## 4. Optimization Strategy
Rendering dense grass and fullscreen effects requires mindful engineering.

* **GPU Instancing:** The grass utilizes Unity's Terrain Detail system, which leverages GPU instancing to render thousands of blades with minimal draw calls.
* **Orthographic Economy:** The Terrain Blending camera (Page A) is strictly Orthographic and culls everything except the ground, ensuring the additional render pass is as cheap as possible.
* **Feature Toggling:** The Retro Shader graph utilizes `Branch` nodes to completely bypass expensive logic (like Palette Swapping) when the feature is disabled, saving GPU cycles.

---
*Return to [README](https://github.com/HangyBoi/Slice-of-Post-Soviet-Yard)*
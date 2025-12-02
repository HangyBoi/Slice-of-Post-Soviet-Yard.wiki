# Welcome to the Slice of Post-Soviet Yard Wiki

![5video-ezgif com-optimize](https://github.com/user-attachments/assets/a88a6b25-b3c1-43d3-b0ea-a0450350dea8)

## 👋 Introduction
Welcome to the technical documentation for **Slice of Post-Soviet Yard**. This wiki details the engineering journey of building a stylized, atmospheric environment in Unity's Universal Render Pipeline (URP).

This project goes beyond standard asset placement; it is an exercise in **Technical Art**—building a custom rendering stack that bridges the gap between raw engine logic and artistic vision.

## 📚 Documentation Structure

The documentation is structured into three logical layers, moving from individual surface geometry up to the global render pipeline and final assembly.

### [📐 Part A: The Living World (Geometry)](https://github.com/HangyBoi/Slice-of-Post-Soviet-Yard/wiki/A.-The-Living-World:-Engineering-Reactive-Geometry)
* **The Grass:** Engineering a reactive foliage system using **Render Textures** for terrain blending and **Vertex Animation** for wind.
* **The Water:** Creating depth-aware water with refraction masking and climbing foam logic.
* **HLSL Integration:** Utilizing Custom Function Nodes to bypass Shader Graph lighting limitations.

### [📷 Part B: The Digital Lens (Pipeline)](https://github.com/HangyBoi/Slice-of-Post-Soviet-Yard/wiki/B.-The-Digital-Lens:-Pipeline-&-Post%E2%80%90Processing)
* **The Retro Stack:** Implementing a Playstation-1 aesthetic (Pixelation, Dithering, Quantization) using **Fullscreen Renderer Features**.
* **Pipeline Engineering:** Solving the critical "Fog vs. Transparency" sorting bug by manipulating URP injection points.
* **Atmosphere:** Creating volumetric-style fog using math-based height and horizon fading.

### [🎨 Part C: Scene Assembly](https://github.com/HangyBoi/Slice-of-Post-Soviet-Yard/wiki/C.-Scene-Assembly:-Composition-&-Optimization)
* **Composition:** Translating photography principles into 3D scene layout.
* **Lighting Strategy:** Using light to create narrative "pockets" in the fog.
* **Optimization:** Strategies for managing GPU instancing and Render Texture economy.

---
[⬅️ Return to Main Repository](https://github.com/HangyBoi/Slice-of-Post-Soviet-Yard)
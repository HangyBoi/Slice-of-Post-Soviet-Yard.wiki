> **[INSERT GIF HERE: A close-up looped video showing the grass swaying in the wind and the water waves undulating. This establishes the "living" aspect of the geometry.]**

## 1. Introduction: From Static to Reactive
While the Render Pipeline handles the global atmosphere, the "soul" of the scene lives in how individual surfaces react to light and time. This page breaks down the logic behind the two most complex materials in the project: the **Vertex-Animated Grass** and the **Depth-Aware Water**. 

Both shaders were built with a philosophy of "reactive geometry"—objects that know where they are in the world, how deep the water is, or how strong the wind is blowing.

---

## 2. The Grass Shader: Organic Motion

The grass isn't just a static mesh; it uses vertex manipulation to simulate organic movement without the overhead of physics calculations.

### The Sway Logic (Vertex Displacement)
To simulate a gentle breeze, I manipulated the vertex positions in Object Space.
* [cite_start]**The Math:** I used `Sine` and `Cosine` time nodes combined with a **Gradient Noise** node[cite: 298].
* **The Control:** The noise provides a pseudo-random offset so the entire field doesn't sway in perfect unison. [cite_start]Parameters like `Sway Scale` and `Sway Intensity` allow for fine-tuning the "stiffness" of the grass[cite: 298].
* **The Anchor:** A crucial detail was ensuring the vertices at the *base* of the mesh remained fixed. [cite_start]I masked the displacement so it primarily affects the top of the blades, keeping the roots grounded[cite: 317].

### The Wind Gusts
To simulate stronger weather patterns, I added a secondary layer of motion:
* [cite_start]**Technique:** Sampling a tiling **Wind Noise Texture** using World Position[cite: 306].
* **Animation:** The texture UVs are scrolled over time. [cite_start]When the "bright" parts of the noise texture pass over a grass blade, a stronger offset vector is added to the vertex position, simulating a gust passing through the field [cite: 307-308].

> **[INSERT GIF HERE: A split screen comparison. Left: Grass with basic sine sway. Right: Grass with the added "Wind Noise" layer showing the gusts moving across the field.]**

---

## 3. The Water Shader: Depth & Refraction

The water shader relies heavily on the **Depth Buffer** to tell the story of what lies beneath the surface. It is designed to handle variable depth, refraction, and shoreline interactions automatically.

### Depth-Based Coloring
Water shouldn't be a uniform blue. It needs to be transparent in the shallows and dark in the deep.
* [cite_start]**Implementation:** I calculated the distance between the water surface (Screen Position) and the geometry behind it (**Scene Depth** node) [cite: 364-366].
* [cite_start]**The Result:** This depth factor drives a `Lerp` node, blending smoothly between a defined `Shallow Color` and `Deep Color` [cite: 367-368].

### Refraction & The "Underwater" Artifact
Real water bends light. [cite_start]I simulated this by taking the Scene Color and offsetting its UVs based on the water's Normal Map intensity [cite: 380-381]. However, this introduced a common graphical bug:

* **The Bug:** Objects *in front* of the water (like a bridge pillar above the surface) were being refracted as if they were underwater.
* **The Fix:** I implemented a depth-check mask using a `Step` node. [cite_start]By comparing the `Scene Depth` with the water's surface depth, I masked out the refraction effect for any pixels closer to the camera than the water itself [cite: 382-383].

### The "Climbing Foam" Logic
Foam is generated where the water intersects with other geometry. I calculated this by measuring the depth difference between the water and the opaque geometry.
* **The Issue:** Initially, the foam would "climb" up vertical objects (like walls or pillars) far above the water line because the depth difference was small even if the vertical distance was high.
* **The Solution:** I added a vertical masking logic ("Negating Extra Foam") that checks the vertical position relative to the intersection point. [cite_start]This aggressively masks out foam pixels that are physically too high up the object, keeping the foam strictly at the waterline [cite: 441-442].

> **[INSERT DIAGRAM/IMAGE HERE: A breakdown of the Water Node Graph showing the "Depth Fade," "Refraction Masking," and "Foam Logic" groups.]**

---

## 4. Custom Lighting: Breaking the Graph Limits

While Shader Graph is powerful, it sometimes struggles with complex lighting loops or custom shadow behaviors.

### The HLSL Solution
[cite_start]To achieve specific stylized shading and ensure the grass reacted correctly to shadows (which was tricky due to the orthographic camera terrain blending setup), I utilized a **Custom Function Node** containing **HLSL** code[cite: 270].
* **Function:** `MainLight`
* **Inputs:** World Position, Normal Vector.
* [cite_start]**Process:** Accesses the main light's direction, color, and attenuation directly from the URP library to calculate a custom diffuse term and shadow attenuation[cite: 271].
* [cite_start]**Stylization:** The output shadow attenuation is fed into a `Smoothstep` node to create a sharp, stylized transition between light and dark, rather than a realistic soft falloff[cite: 272].

```hlsl
// Conceptual Example of the HLSL Logic used
void MainLight_float(float3 WorldPos, out float3 Direction, out float3 Color, out float ShadowAtten)
{
    #ifdef SHADERGRAPH_PREVIEW
        Direction = float3(0.5, 0.5, 0);
        Color = 1;
        ShadowAtten = 1;
    #else
        Light mainLight = GetMainLight(GetShadowCoord(GetVertexPositionInputs(WorldPos)));
        Direction = mainLight.direction;
        Color = mainLight.color;
        ShadowAtten = mainLight.shadowAttenuation;
    #endif
}
```


---

*Next Page: Finalizing the mood with Atmosphere, Lighting, and Optimization.*
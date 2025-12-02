![image16](https://github.com/user-attachments/assets/c50f66c7-dcc6-4ae5-8ba0-6c8400148228)

## 1. Introduction: From Static to Reactive
While the Render Pipeline handles the global atmosphere, the "soul" of the scene lives in how individual surfaces react to light and time. This page breaks down the logic behind the two most complex materials in the project: the **Vertex-Animated Grass** and the **Depth-Aware Water**. 

Both shaders were built with a philosophy of "reactive geometry"—objects that know where they are in the world, how deep the water is, or how strong the wind is blowing.

---

## 2. The Grass Shader: Organic Motion

The grass isn't just a static mesh; it uses vertex manipulation to simulate organic movement without the overhead of physics calculations.

![Movie_Slice-of-Post-Soviet-Yard_Grass_Video_009-ezgif com-optimize](https://github.com/user-attachments/assets/ae3a778d-f489-46ab-aa83-6d9b7a68aa8c)

*Grass with the added "Wind Noise" layer showing the gusts moving across the field. Wind settings were controlled during presentation.*

### The Sway Logic (Vertex Displacement)
To simulate a gentle breeze, I manipulated the vertex positions in Object Space.
* **The Math:** I used `Sine` and `Cosine` time nodes combined with a **Gradient Noise** node.
* **The Control:** The noise provides a pseudo-random offset so the entire field doesn't sway in perfect unison. Parameters like `Sway Scale` and `Sway Intensity` allow for fine-tuning the "stiffness" of the grass.
* **The Anchor:** A crucial detail was ensuring the vertices at the *base* of the mesh remained fixed. I masked the displacement so it primarily affects the top of the blades, keeping the roots grounded.

### The Wind Gusts
To simulate stronger weather patterns, I added a secondary layer of motion:
* **Technique:** Sampling a tiling **Wind Noise Texture** using World Position.
* **Animation:** The texture UVs are scrolled over time. When the "bright" parts of the noise texture pass over a grass blade, a stronger offset vector is added to the vertex position, simulating a gust passing through the field.

<img alt="image" src="https://github.com/user-attachments/assets/84aa25d2-c2da-4e5e-b520-2d4292a39d50" />

*Full Stylized Grass Shader Graph*

---

## 3. The Water Shader: Depth & Refraction

The water shader relies heavily on the **Depth Buffer** to tell the story of what lies beneath the surface. It is designed to handle variable depth, refraction, and shoreline interactions automatically.

![Movie_Slice-of-Post-Soviet-Yard_Water_Video_002-ezgif com-crop](https://github.com/user-attachments/assets/0268814e-636e-4150-9e00-1f4556fb8ec8)

*Water with added Depth Color, Refraction, and Foam layer. Water settings were controlled during presentation.*

### Depth-Based Coloring
Water shouldn't be a uniform blue. It needs to be transparent in the shallows and dark in the deep.
* **Implementation:** I calculated the distance between the water surface (Screen Position) and the geometry behind it (**Scene Depth** node).
* **The Result:** This depth factor drives a `Lerp` node, blending smoothly between a defined `Shallow Color` and `Deep Color`.

<img alt="image" src="https://github.com/user-attachments/assets/ccc5faf1-6ecd-4f70-9118-80ddecab53f4" />

*Depth-Based Coloring based on the screen position of the objects and water shader.*

### Refraction & The "Underwater" Artifact
Real water bends light. I simulated this by taking the Scene Color and offsetting its UVs based on the water's Normal Map intensity. However, this introduced a common graphical bug:

* **The Bug:** Objects *in front* of the water (like a bridge pillar above the surface) were being refracted as if they were underwater.
* **The Fix:** I implemented a depth-check mask using a `Step` node. By comparing the `Scene Depth` with the water's surface depth, I masked out the refraction effect for any pixels closer to the camera than the water itself.

<img alt="image8" src="https://github.com/user-attachments/assets/ce1b6e6f-9b2f-468b-8796-26b11ea395c4" />

*The abovementioned issue which is solved by the correct scene-depth check and masking.*

### The "Climbing Foam" Logic
Foam is generated where the water intersects with other geometry. I calculated this by measuring the depth difference between the water and the opaque geometry.
* **The Issue:** Initially, the foam would "climb" up vertical objects (like walls or pillars) far above the water line because the depth difference was small even if the vertical distance was high.
* **The Solution:** I added a vertical masking logic ("Negating Extra Foam") that checks the vertical position relative to the intersection point. This aggressively masks out foam pixels that are physically too high up the object, keeping the foam strictly at the waterline.

<img alt="image22" src="https://github.com/user-attachments/assets/fdd177c5-004a-4652-9ec2-c1370c54f3bd" />

*Another issue which is solved by vertical masking and negating the foam.*

<img alt="image" src="https://github.com/user-attachments/assets/75b2b22d-7c0b-4a2d-b102-cd2c7c146c44" />

*Full Stylized Water Shader Graph*

---

## 4. Custom Lighting: Breaking the Graph Limits

While Shader Graph is powerful, it sometimes struggles with complex lighting loops or custom shadow behaviors.

### The HLSL Solution
To achieve specific stylized shading and ensure the grass reacted correctly to shadows (which was tricky due to the orthographic camera terrain blending setup), I utilized a **Custom Function Node** containing **HLSL** code.
* **Function:** `MainLight`
* **Inputs:** World Position, Normal Vector.
* **Process:** Accesses the main light's direction, color, and attenuation directly from the URP library to calculate a custom diffuse term and shadow attenuation.
* **Stylization:** The output shadow attenuation is fed into a `Smoothstep` node to create a sharp, stylized transition between light and dark, rather than a realistic soft falloff.

```hlsl
#ifdef SHADERGRAPH_PREVIEW
    direction = normalize(float3(-0.5,0.5,-0.5));
    color = float3(1,1,1);
    shadowAtten = 1;
#else
    #if defined(UNIVERSAL_PIPELINE_CORE_INCLUDED)
        float4 shadowCoord = TransformWorldToShadowCoord(worldPos);
        Light mainLight = GetMainLight(shadowCoord);
        direction = mainLight.direction;
        color = mainLight.color;
        shadowAtten = mainLight.shadowAttenuation;
    #else
        direction = normalize(float3(-0.5, 0.5, -0.5));
        color = float3(1, 1, 1);
        shadowAtten = 1;
    #endif
#endif
```

---

*Next Page: Finalizing the mood with Atmosphere, Lighting, and Optimization.*
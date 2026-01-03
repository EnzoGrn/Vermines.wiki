This page is dedicated to optimizing the game we use and explaining how to reproduce these optimizations. Most of the techniques described here rely on Unity features that we try to use to their fullest potential.

Here is a useful [reference link](https://docs.unity3d.com/6000.3/Documentation/Manual/analysis.html) containing several optimization tools and explanations provided by Unity. Some of them are already implemented in our project, but you may find additional techniques to help optimize a Unity game.

---

# Assets Optimization

One of the simplest ways to optimize a game is through asset compression. In our case, we focused on two main types of assets:
- 2D assets (sprites)
- 3D models (from Synty)

### 2D Assets Compression
Let’s start with 2D assets. Before modifying the import settings of an asset, it is important to understand how these settings work and what result we want to achieve. Depending on the type of sprite used, certain configurations are more appropriate than others.

The following illustration highlights the differences between several important settings:
<img width="1692" height="auto" alt="image" src="https://github.com/user-attachments/assets/de4b76d3-0a20-4e64-b6b7-6675570a3edd"/>

Take some time to review this comparison before adjusting your settings. Depending on the type of asset, compression may or may not be applicable.

In Vermines, we chose to use bilinear filtering with mipmaps for card assets. While this is not an optimization in terms of memory, it improves visual quality.
For NPCs, however, we used a different approach: point filtering, which allows compression. This enabled us to reduce the size of these assets by half without any noticeable loss in quality.

### 3D Assets Compression

Unity provides two well-known methods to optimize 3D assets:

- **Mesh compression**

Setting mesh compression to a low level usually has little impact on visual quality, except for models with a very low triangle count (such as low-poly assets). Since Vermines uses low-poly models, this method can be too aggressive and may degrade the visuals, even though it is effective at reducing file size.

- **Vertex compression per channel**

This approach allows finer control over which vertex data is compressed. Important thing to know is that Mesh Compression overrides Vertex compression per channel.

For Vermines, we chose vertex compression per channel, as it provides a good balance between optimization and visual fidelity.
More details can be found in this Unity resource (page 30):
[Unity Console & PC Game Performance Optimization](https://unity.com/resources/console-pc-game-performance-optimization-unity-6?isGated=false)

---

# Rendering Optimization

## Static Batching

Static batching is a [draw call batching](https://docs.unity3d.com/2022.2/Documentation/Manual/DrawCallBatching.html) method that combines meshes that don’t move to reduce [draw calls](https://docs.unity3d.com/2022.2/Documentation/Manual/optimizing-draw-calls.html). It transforms the combined meshes into world space and builds one shared vertex and index buffer for them.

To use static batching it is quite simple, you just have to toggle 'Batching static' from the top left dropdown static menu in the inspector of a gameobject.

<img width="443" height="280" alt="image" src="https://github.com/user-attachments/assets/958eb487-fac4-4822-8280-20fc31b10ec8" />

You may also need to toggle the static batching in the player settings if it is not already the case.

⚠️(No longer in use since the GPU Resident Drawer is now active, static batching doesn't really make difference in our case)

## GPU Resident Drawer

The **GPU Resident Drawer** (available in both **URP** and **HDRP**) is a GPU-driven rendering system designed to significantly reduce CPU overhead. By shifting draw-call management to the GPU, it provides noticeable performance improvements while remaining fully cross-platform.
It is designed to work **out of the box** with existing projects.

To enable and understand this feature, refer to:

* **Unity Console & PC Game Performance Optimization** (page 93)
  👉 [Link](https://unity.com/resources/console-pc-game-performance-optimization-unity-6?isGated=false)
* This Unity discussion thread, which provides additional technical insights:
  👉 [GPU-driven rendering in Unity](https://discussions.unity.com/t/gpu-driven-rendering-in-unity/930675)

### Render Pipeline Setup

You will most likely need to enable the GPU Resident Drawer **for each URP Render Pipeline Asset**, for example:

* Very Low Quality
* Low Quality
* Medium Quality
* High Quality
* Ultra Quality
* …

### Performance Results

On *Vemines*, using the **Ultra Universal Render Pipeline Asset**, we observed a significant performance gain, reducing GPU frame time from approximately **~9 ms to ~6–7 ms**:

<img width="371" height="284" alt="GPU Resident Drawer Performance Before" src="https://github.com/user-attachments/assets/98a96660-4273-4d90-bd9e-50b5ee59033f" />

<img width="377" height="331" alt="GPU Resident Drawer Performance After" src="https://github.com/user-attachments/assets/30219d9d-3004-4260-bf16-a596b666d3cc" />

Here is the exaplanation of the values above:
- FPS: Frames per second
- CPU Main: Total time to process one frame (and update the Editor for all windows)
- CPU Render: Total time to render one frame of the Game view
- Batches: Groups of draw calls to be drawn together
- Tris (triangles) and Verts (vertices): Mesh geometry
- SetPass calls: The number of times Unity must switch shader passes to render the GameObjects on-screen; each pass can introduce extra CPU overhead.

## Occlusion Culling and Frustum Culling

**Occlusion culling** prevents Unity from rendering GameObjects that are completely hidden (occluded) by other objects, reducing unnecessary GPU work.

There are **two ways** to use occlusion culling. Both are described below, but we primarily rely on the **second approach**, which provides better GPU-side optimizations.


### Method 1 – Static Occlusion Culling

1. Select a GameObject in the scene.
2. In the **Inspector**, open the **Static** dropdown (top-left).
3. Enable:

   * **Occluder Static** → the object can hide other objects.
   * **Occludee Static** → the object can be hidden by occluders.

In most cases, objects are marked as **both Occluder and Occludee**.

> For very large objects (e.g. terrain, large buildings), marking them as *Occludee* may not be necessary, as they are unlikely to be fully hidden by other geometry.

### Method 2 – GPU-Driven Occlusion Culling (Recommended)

This method relies on the **GPU Resident Drawer** and is only available with **URP or HDRP**.

To enable it, follow:

* Unity documentation:
  👉 [Enable the GPU Resident Drawer](https://docs.unity3d.com/6000.3/Documentation/Manual/urp/gpu-resident-drawer.html#enable-the-gpu-resident-drawer)
* Or **Unity Console & PC Game Performance Optimization** (page 95):
  👉 [Book link](https://unity.com/resources/console-pc-game-performance-optimization-unity-6?isGated=false)

### Required Additional Setting

For each **Universal Render Pipeline Asset**, you must update the following setting:

* **Rendering → Depth Texture Mode → After Opaque**

Without this setting:

* **Frustum culling works correctly**
* **Occlusion culling seems to fail hidding GameObjects**, even though it is enabled


### Frustum Culling Reminder

When **Occlusion Culling** is enabled on a **Camera**, **Frustum Culling** is always applied automatically.

**Frustum culling** hides GameObjects that fall outside the camera’s field of view, while **occlusion culling** hides objects that are inside the view but blocked by other geometry.

---

This page is dedicated to optimizing the game we use and explaining how to reproduce these optimizations. Most of the techniques described here rely on Unity features that we try to use to their fullest potential.

Here is a useful [reference link](https://docs.unity3d.com/6000.3/Documentation/Manual/analysis.html) containing several optimization tools and explanations provided by Unity. Some of them are already implemented in our project, but you may find additional techniques to help optimize a Unity game.

---

## Assets Optimization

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

## Rendering Optimization

### Static Batching

Static batching is a [draw call batching](https://docs.unity3d.com/2022.2/Documentation/Manual/DrawCallBatching.html) method that combines meshes that don’t move to reduce [draw calls](https://docs.unity3d.com/2022.2/Documentation/Manual/optimizing-draw-calls.html). It transforms the combined meshes into world space and builds one shared vertex and index buffer for them.

To use static batching it is quite simple, you just have to toggle 'Batching static' from the top left dropdown static menu in the inspector of a gameobject.

<img width="443" height="280" alt="image" src="https://github.com/user-attachments/assets/958eb487-fac4-4822-8280-20fc31b10ec8" />

You may also need to toggle the static batching in the player settings if it is not already the case.

⚠️(No longer in use since the GPU Resident Drawer is now active, static batching doesn't really make difference in our case)

### GPU Resident Drawer

The GPU Resident Drawer (available for both URP and HDRP) is a GPU-driven rendering system designed to optimize CPU time, offering significant performance benefits. It supports cross-platform rendering and is designed to work out-of-the-box with existing projects.

To implment it please read the [Unity Console & PC Game Performance Optimization](https://unity.com/resources/console-pc-game-performance-optimization-unity-6?isGated=false) (page 93) or read this [thread](https://discussions.unity.com/t/gpu-driven-rendering-in-unity/930675) that gives more details.

You will probably need to make this setup for every urp assets reder pipeline for:
- very low quality
- low quality
- medium quality
- high quality
- ...

For vemines using the ultra universal render pipeline asset we can observe big improvement ~9ms to ~6-7ms:

<img width="371" height="284" alt="Capture d&#39;écran 2026-01-03 135545" src="https://github.com/user-attachments/assets/98a96660-4273-4d90-bd9e-50b5ee59033f" />

<img width="377" height="331" alt="Capture d&#39;écran 2026-01-03 135442" src="https://github.com/user-attachments/assets/30219d9d-3004-4260-bf16-a596b666d3cc" />


### Occlusion Culling and Frustrum Culling

Occlusion culling is a process which prevents Unity from performing rendering calculations for GameObjects that are completely hidden from view (occluded) by other GameObjects.

There is two different way of using it, both will be presented but we will the second option that provides better optmizations using the GPU.

To enable the first one go back to the same top left dropdown static menu in the inspector of a gameobject and toggle occluder static (can hide occludee static objects) and occludee (can be hidden by the occluder static objects).

Generally speaking most of the objects use both occluder and ocludee. Maybe in some case for really big object it is not necessary to hide them because there are just too big to be hidden by an occluder.

The second option focus on the GPU Resident Drawer. It can only be used with URP or HDRP. Please follow this links that provides the steps to implement it: [link](https://docs.unity3d.com/6000.3/Documentation/Manual/urp/gpu-resident-drawer.html#enable-the-gpu-resident-drawer) or using this book (page 95):
[Unity Console & PC Game Performance Optimization](https://unity.com/resources/console-pc-game-performance-optimization-unity-6?isGated=false)

You'll also need to change a setting of each universal render data asset. In the rendering section change the depth texture mode to after opaque. Without this parameter the frustrum culling works but the occlusion culling seems not to be able to hide gameobjects.


Note that when we enable occlusion culling on a camera, frustrum culling is also applied. Frustrum culling is used to hide gameobjects that are not present in the actual field of view of the camera.
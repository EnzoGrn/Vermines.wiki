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
# Awesome XR Toolkit

A short, checked list of tools for making AR, VR and 3D for the web and headsets. Each entry says **what it's for**, so you can choose without opening forty tabs.

![Make, reduce, compress, then check on a phone](docs/how.jpg)

**Contents:** [Start here](#start-here) · [Web](#web) · [Engines](#engines) · [Phone and social AR](#phone-and-social-ar) · [Free 3D assets](#free-3d-assets) · [Making and fixing models](#making-and-fixing-models) · [Preparing a model for XR](#preparing-a-model-for-xr) · [Capturing the real world](#capturing-the-real-world) · [Testing and debugging](#testing-and-debugging) · [Standards](#standards) · [Learning](#learning)

## Start here

| I want to… | Use |
|---|---|
| Put a 3D product on a web page, with AR | [model-viewer](https://modelviewer.dev) |
| Build a VR page with almost no code | [A-Frame](https://aframe.io/docs/) |
| Build something custom for the web | [three.js](https://threejs.org/manual/) |
| Make AR appear on a printed picture | [MindAR](https://github.com/hiukim/mind-ar-js) |
| Make a headset game | [Unity](https://learn.unity.com) or [Godot](https://docs.godotengine.org/en/stable/tutorials/xr/index.html) |
| Make a face filter for Snapchat | [Lens Studio](https://developers.snap.com/lens-studio/home) |
| Turn a real place into 3D | [Nerfstudio](https://docs.nerf.studio) |

## Web

- [three.js](https://threejs.org/examples/?q=webxr) - The most used 3D library for the web. This link opens its XR examples.
- [Babylon.js](https://doc.babylonjs.com/features/featuresDeepDive/webXR/) - A complete engine with strong XR helpers built in.
- [A-Frame](https://aframe.io/docs/) - VR scenes written like HTML. The gentlest start.
- [PlayCanvas](https://developer.playcanvas.com/user-manual/xr/) - An engine with an online editor.
- [model-viewer](https://modelviewer.dev) - One HTML tag for a 3D model, with AR on Android and iPhone.
- [pmndrs/xr](https://github.com/pmndrs/xr) - XR for React Three Fiber.
- [Wonderland Engine](https://wonderlandengine.com) - An editor and engine built for WebXR.
- [Needle Engine](https://needle.tools) - Bring Unity or Blender scenes to the web.

## Engines

- [Unity XR Interaction Toolkit](https://docs.unity3d.com/Packages/com.unity.xr.interaction.toolkit@3.0/manual/index.html) - Grabbing, pointing and moving, ready made.
- [Unity AR Foundation](https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@6.0/manual/index.html) - One API for ARKit and ARCore.
- [Unreal Engine XR](https://dev.epicgames.com/documentation/en-us/unreal-engine/developing-for-xr-experiences-in-unreal-engine) - For high-end visuals.
- [Godot XR](https://docs.godotengine.org/en/stable/tutorials/xr/index.html) - Free and open source.
- [StereoKit](https://stereokit.net) - Small C# library for mixed reality apps.
- [LÖVR](https://github.com/bjornbytes/lovr) - Tiny and fast. VR in Lua.

## Phone and social AR

- [ARKit](https://developer.apple.com/augmented-reality/arkit/) - Apple's AR for iPhone, iPad and Vision Pro.
- [ARCore](https://developers.google.com/ar) - Google's AR for Android.
- [AR Quick Look](https://developer.apple.com/augmented-reality/quick-look/) - Show a USDZ model in AR on iPhone without an app.
- [AR.js](https://github.com/AR-js-org/AR.js) - Marker, image and location AR in the browser.
- [MindAR](https://github.com/hiukim/mind-ar-js) - Image and face tracking in the browser.
- [MediaPipe Face Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/face_landmarker) - Face points and head position, on the device.
- [8th Wall](https://www.8thwall.org) - World tracking that also runs on iPhone browsers, now being released openly. Read the licence for each part before using it.
- [Lens Studio](https://developers.snap.com/lens-studio/home) - Snapchat and Spectacles effects.

## Free 3D assets

Licences differ, sometimes per model. **Check each file before you publish.**

- [Poly Haven](https://polyhaven.com) - Models, textures and lighting. CC0: no credit needed.
- [ambientCG](https://ambientcg.com) - Surface textures. CC0.
- [Kenney](https://kenney.nl) - Clean game assets in matching sets. Mostly CC0.
- [Quaternius](https://quaternius.com) - Low-poly characters and props that suit headsets.
- [Poly Pizza](https://poly.pizza) - Search thousands of low-poly models. Licence shown on each.
- [Sketchfab](https://sketchfab.com) - The largest library. Filter by "downloadable" and read the licence.
- [Mixamo](https://www.mixamo.com) - Characters and animation. Needs a free Adobe account.
- [glTF Sample Assets](https://github.com/KhronosGroup/glTF-Sample-Assets) - Reference models for testing your renderer.

## Making and fixing models

- [Blender](https://www.blender.org) - Free, and does everything on this page.
- [glTF Report](https://gltf.report) - Drop in a file and see what makes it heavy. Can compress it too.
- [glTF Transform](https://gltf-transform.dev) - Optimise files from the command line.
- [meshoptimizer](https://meshoptimizer.org) - Simplify and compress shapes.
- [KTX Software](https://github.com/KhronosGroup/KTX-Software) - Textures that stay small in graphics memory.
- [Draco](https://google.github.io/draco/) - Another way to compress shapes. Smaller downloads, slower to open.

## Preparing a model for XR

A beautiful model that takes ten seconds to load isn't beautiful. Work through this in order.

**1. Fix the basics in Blender**
- Real size in metres. Apply scale before you export.
- Put the origin where the object touches the floor, so it can be placed.
- Delete what nobody will see: hidden faces, the inside of drawers.

**2. Reduce**
- Join parts that share a material. Every separate part and material costs a draw call.
- Replace small modelled detail with a normal map.

**3. Compress**

```
npx @gltf-transform/cli optimize chair.glb chair-small.glb --compress meshopt --texture-compress ktx2
```

KTX2 needs [KTX Software](https://github.com/KhronosGroup/KTX-Software) installed. Without it, use `--texture-compress webp`.

**4. Check**
- Run the [glTF Validator](https://github.khronos.org/glTF-Validator/).
- Open it on the slowest device you support.

**File size and memory aren't the same.** A 300 KB JPEG at 4096 × 4096 grows to about 85 MB in graphics memory, because JPEG has to be fully unpacked. KTX2 stays compressed. This is the most common reason a small file crashes a phone.

| Good starting target | Phone AR | Standalone headset |
|---|---|---|
| Triangles in one main object | under 100,000 | under 50,000 |
| Largest texture | 2048 px | 2048 px, 1024 for small things |
| Download | under 5 MB | under 10 MB |

*These are rules of thumb. Measure your own scene.*

## Capturing the real world

- [COLMAP](https://colmap.github.io) - Works out where each photo was taken. Many other tools depend on it.
- [Nerfstudio](https://docs.nerf.studio) - Train and view captured scenes.
- [3D Gaussian Splatting](https://github.com/graphdeco-inria/gaussian-splatting) - The original research code. Its licence limits commercial use.
- [Spark](https://github.com/sparkjsdev/spark) - Show splats in three.js.
- [GaussianSplats3D](https://github.com/mkkellogg/GaussianSplats3D) - An earlier three.js splat viewer, with a readable codebase.
- [SuperSplat](https://superspl.at) - Clean, edit and share splats in the browser.

## Testing and debugging

- [Immersive Web Emulator](https://github.com/meta-quest/immersive-web-emulator) - A pretend headset inside your browser.
- [IWER](https://github.com/meta-quest/immersive-web-emulation-runtime) - The same idea as a library, for automatic tests.
- [RenderDoc](https://renderdoc.org) - See every draw call in a frame.
- [stats.js](https://github.com/mrdoob/stats.js) - A small frame rate counter for web pages.
- [Monado](https://monado.freedesktop.org) - An open source OpenXR runtime for Linux.

## Standards

- [WebXR](https://immersiveweb.dev) - AR and VR in browsers, with a browser support table.
- [OpenXR](https://www.khronos.org/openxr/) - One API for native headset apps.
- [WebXR Input Profiles](https://github.com/immersive-web/webxr-input-profiles) - Models and button maps for controllers.
- [glTF Validator](https://github.khronos.org/glTF-Validator/) - Is my file correct?

## Learning

- [WebXR Samples](https://immersive-web.github.io/webxr-samples/) - Small examples from the people who write the standard.
- [WebXR on MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebXR_Device_API) - The clearest reference.
- [WebGL Fundamentals](https://webglfundamentals.org) - What libraries do for you, explained from zero.
- [The Book of Shaders](https://thebookofshaders.com) - Start writing shaders.
- [Three.js Journey](https://threejs-journey.com) - A thorough paid course.
- [Unity Learn](https://learn.unity.com) - Free official lessons.

More lists: [awesome-webxr](https://github.com/msurguy/awesome-webxr), [Awesome-ARKit](https://github.com/olucurious/Awesome-ARKit).

## Contributing

Suggest a tool by opening an issue. It should be:

1. useful for AR, VR or 3D on the web or headsets
2. something you have used yourself
3. still working, with a clear licence or price

Add one plain sentence on what it's for. No sales language.

## Licence

The list is [CC0](https://creativecommons.org/publicdomain/zero/1.0/): copy it freely. Each tool keeps its own licence. Links were checked in December 2026.

Headset photo on the cover: "Oculus Quest II" by Maximilian Prandstaetter, [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/), from Wikimedia Commons, cropped and placed on white.

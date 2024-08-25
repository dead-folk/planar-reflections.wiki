#### BACK > [Scripting API](https://github.com/dead-folk/planar-reflections/wiki/Scripting-API)
---

Mirror instance **Component**. See [Getting started](https://github.com/dead-folk/planar-reflections/wiki/Getting-Started) for more information.

## Public Properties

**offest** (float [get set]) - Offset value for oplique near clip plane.

**layerMask** (LayerMask [get set]) - Which layers should the Mirror render.

**scope** (OutputScope [get set]) - Global output renders to the global texture. Only one Mirror can be global. Local output renders to one texture per Mirror, this is set on all elements of the Renderers list.

**renderers** (List Renderer [get set]) - Renderers to set the reflection texture on.

**textureScale** (float [get set]) - Scale value applied to the size of the source camera texture.

**allowHDR** (MirrorCameraOverride [get set]) - Should reflections be rendered in HDR.

**allowMSAA** (MirrorCameraOverride [get set]) - Should reflections be resolved with MSAA.

<div align="center">

# ![Logo](images/logo.png)
### ComfyUI workflows & subgraphs by Luckytime

Assets may have been created with AI assistance. Assets may require custom nodes.
</div>

### Table of Contents
- [2:3](#2:3)
- [Extrude](#extrude)
- [Crop](#crop)
- [Cutout](#cutout)
- [Ideogram 4.6 Masked Edit](#ideogram-4.6-masked-edit)
- [Info](#info)

# 2:3

<div align="center">

![TwoThree1](images/twothree1.png)
</div>

This algorithm calculates how many pixels would need to be added or subtracted to each dimension to reach a 2:3 aspect ratio. It accounts for orientation and calculates the upper and lower bound at the same time.

<div align="center">

![TwoThree2](images/twothree2.png)
</div>

This could probably be adapted for more aspect ratios and a custom combo, for future reference.

# Extrude

<div align="center">

![Extrude1](images/extrude1.png)
</div>

This subgraph does something you can't find anywhere else. If you ask anyone else how to extrude an image, they are obligated to pull out a sacrificial dagger and slit their own throat to keep the secret from getting out. With this subgraph, you get it for free.

<div align="center">

![Extrude2](images/extrude2.png)
</div>

Here it is. Every edge and corner is procedurally cropped to 1 pixel, then resized before all the pieces are composited on a canvas with a predefined area. And remember: I am NOT suicidal.

# Crop

<div align="center">

![Crop1](images/crop1.png)
</div>

This crop subgraph simplifies Comfy's crop node to make it easy to use like it should have always been.

<div align="center">

![Crop1](images/crop1.png)
</div>

The original crop node is used inside the subgraph, but is being deprecated and replaced with a node that only works with nodes 2.0. The node still exists in the code but you can't search for it anymore. [#17748](https://github.com/Comfy-Org/ComfyUI_frontend/issues/17748)

# Cutout

<div align="center">

![Cutout1](images/cutout1.png)
</div>

It removes the background and composites the subject on a white background, useful for reference models. I settled on the name "cutout" but this subgraph could've also been called "remove background", "isolate", or "silo".

<div align="center">

![Cutout2](images/cutout2.png)
</div>

# Ideogram 4.6 Masked Edit

<div align="center">

![Ideogram1](images/ideogram1.png)
</div>

This workflow uses Ideogram 4.6 to edit images without altering any pixels that are not intended to change. Ideogram uses a special snapback node to return pixels to their original state which is very reliable, but it may not always be 100% perfect. For that, you can mask only the part of the image that was edited with a number of masking options.

<div align="center">

![Ideogram2](images/ideogram2.png)
</div>

The Mask subgraph also pads the image to 32 pixels on both edges to avoid pixel drift.

<div align="center">

![Ideogram3](images/ideogram3.png)
</div>

The Edit subgraph crops the extra padding after the edit and the image is composited with the original and the mask.

# Info

<div align="center">

![Info1](images/info1.png)
</div>

This subgraph displays general image information that often comes up when working with models. The "pixel correction" is relevant to the encoding process where dimensions that are not divisible by 32 can cause distorted results.

<div align="center">

![Info2](images/info2.png)
</div>

The Power Puter is currently the only node I'm aware of that can programmatically output text, but Comfy has greatly expanded its core functionality in recent years. These will be updated with core replacements as they become available.

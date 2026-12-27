
<div align="center">

# ![Logo](images/logo.png)
### ComfyUI workflows & subgraphs by Luckytime

Assets may require custom nodes.
</div>

## Table of Contents

### Subgraphs
- [2x3](#2x3)
- [Crop](#crop)
- [Cutout](#cutout)
- [Extrude](#extrude)
- [Factor](#factor)
- [Info](#info)
- [Square](#square)

### Workflows
- [Ideogram 4.6 Masked Edit](#ideogram-46-masked-edit)

<br>

# 2x3

This subgraph calculates how many pixels would need to be added or subtracted to each dimension to reach a 2x3 aspect ratio. It accounts for orientation and calculates the upper and lower bound at the same time.

<div align="center">

![TwoThree1](images/twothree1.png)
</div>

This could probably be adapted for more aspect ratios and a custom combo, for future reference.

<div align="center">

![TwoThree2](images/twothree2.png)
</div>

<br>

# Crop

This subgraph simplifies Comfy's crop node to make it easy to use like it should have always been.

<div align="center">

![Crop1](images/crop1.png)
</div>

The original crop node is used inside the subgraph, but is being deprecated and replaced with a node that only works with nodes 2.0. The node still exists in the code but you can't search for it anymore. [#17748](https://github.com/Comfy-Org/ComfyUI_frontend/issues/17748)

<div align="center">

![Crop2](images/crop2.png)
</div>

<br>

# Cutout

This subgraph removes the background and composites the subject on a white background, useful for reference models. I settled on the name "cutout" but this subgraph could've also been called "remove background", "isolate", or "silo".

<div align="center">

![Cutout1](images/cutout1.png)
</div>

<div align="center">

![Cutout2](images/cutout2.png)
</div>

<br>

# Extrude

This subgraph does something you can't find anywhere else. If you ask anyone else how to extrude an image, they are obligated to pull out a sacrificial dagger and slit their own throat to keep the secret from getting out. With this subgraph, you get it for free.

<div align="center">

![Extrude1](images/extrude1.png)
</div>

Here it is. Every edge and corner is procedurally cropped to 1 pixel, then resized before all the pieces are composited on a canvas with a predefined area. And remember: I am NOT suicidal.

<div align="center">

![Extrude2](images/extrude2.png)
</div>

<br>

# Factor

This subgraph factorizes an image's width and height together and gives a list starting with the smallest factor. Factors are the numbers you can scale the image by while keeping the original aspect ratio.

<div align="center">

![Factor1](images/factor1.png)
</div>

For example: a 5x10 image has an aspect ratio of 1x2. If you scale it by 0.5 you get an aspect ratio of 2x5, but if you scale it by 0.2 you retain the original aspect ratio. So 0.2 is a factor of this image while 0.5 is not.

<div align="center">

![Factor2](images/factor2.png)
</div>

To output more or fewer lines, change in the number of loops circled in the image below.

<div align="center">

![Factor3](images/factor3.png)
</div>

<br>

# Ideogram 4.6 Masked Edit

This workflow uses Ideogram 4.6 to edit images without altering any pixels that are not intended to change. Ideogram uses a special snapback node to return pixels to their original state which is very reliable, but it may not always be 100% perfect. For that, you can mask only the part of the image that was edited with a number of masking options.

<div align="center">

![Ideogram1](images/ideogram1.png)
</div>

The Mask subgraph also pads the image to 32 pixels on both edges to avoid pixel drift.

<div align="center">

![Ideogram2](images/ideogram2.png)
</div>

The Edit subgraph crops the extra padding afterward and the image is composited with the original and mask.

<div align="center">

![Ideogram3](images/ideogram3.png)
</div>

<br>

# Info

This subgraph displays general image information that often comes up when working with models. The "pixel correction" is relevant to the encoding process where dimensions that are not divisible by 32 can cause distorted results.

<div align="center">

![Info1](images/info1.png)
</div>

The Power Puter is currently the only node I'm aware of that can programmatically output text, but Comfy has greatly expanded its core functionality in recent years. These will be updated with core replacements as they become available.

<div align="center">

![Info2](images/info2.png)
</div>

<br>

# Square

This subgraph pads an image with black bars to make it square, even if the image has an odd dimension. Square images are useful in avoiding pixel drift when editing with certain models like Qwen Image 2.1.

<div align="center">

![Square1](images/square1.png)
</div>

This subgraph could be adapted for outpainting, which is useful for IPAdapter Plus, which otherwise crops images to a square.

<div align="center">

![Square2](images/square2.png)
</div>

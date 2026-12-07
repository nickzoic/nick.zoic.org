---
title: Tiny Zoo (Part 2) 
summary: Jetson Nano & Infinity-Corrected Lenses
layout: draft
---

## Another cool related project

I'll be talking about Tiny Zoo at [Everything Open 2027](https://2027.everythingopen.au/) 
and it just so happens that Vik Olliver will be there
to talk about [RepRapMicron](https://reprap.org/wiki/RepRapMicron)
which is all about 3D printing / machining at tiny scales.

## Jetson Nano

I want to get this program off my main workstation, and
I happen to have a [Jetson Nano in the junkbox](/art/nvidia-jetson-nano-experiments/)
so figured I might as well use it for this.

It's a neat little system with quite a good GPU.
The [MIPI CSI-2](https://en.wikipedia.org/wiki/Camera_Serial_Interface)
camera interface might come in handy too.

Unfortunately these boards are not really updated any more and use a 
version of [Jetpack](https://developer.nvidia.com/jetpack-sdk-466)
based on Ubuntu 18.04 which is a bit ridiculous and limits Python support
to Python 3.8.
It also comes with vast amounts of rubbish installed: this is an embedded
computer, if I wanted firefox and libreoffice I would have asked for them!

To get the board up to date we need to build a couple of things too:

* [Python 3.11](https://www.caplaz.com/jetson-nano-updating-python/)
* [OpenCV which uses CUDA](https://qengineering.eu/install-opencv-on-jetson-nano.html)

... this is ridiculous really and takes several hours and if I was a 
better person I'd set up a package archive or something so no-one else
has to do it.

## Optics

Tiny Zoo's original optics were a bit disappointing so I figured it was 
worth considering an upgrade.  Modern microscopes use 
[Infinity Corrected Optics](https://en.wikipedia.org/wiki/Objective_%28optics%29#Mechanical_tube_length)
which are a bit confusing so this is an attempt to
understand it in pictures.

"Infinity Corrected" means that rather than forming an image 160 or
180mm away like a normal microscope objective, light from a given point
comes out of the lens in parallel rays, so just as if the point was
infinitely far away.
Importantly, the light from a single point comes out parallel and 
doesn't *converge* to form an image ...

![diagram1](img/diagram1.png)
*Diagram 1*

**BUT** light from different points still comes out in very slightly
different directions, which is how our camera can separate it all out again to
form an image.

In a normal microscope, a lens called the "tube lens"
(because it's in the tube) then bends that light
to converge into an image on its way to the eyepiece.
We're using a camera instead, so there's no tube lens as such,
we just have a camera with a lens focused at infinity.

![diagram2](img/diagram2.png)
*Diagram 2*

We'll be using the
[same IMX577 camera as previously](/art/waveshare-imx577-camera-python/)
the sensor of which has about a 7.6mm diagonal.

A 35mm film camera has a diagonal about 5.7× this, so our "crop factor"
is 5.7 and the objective's designed 200mm focal length works out to almost
exactly 35mm.

![diagram3](img/diagram3.png)
*Diagram 3*

We want all the light coming out the back of the objective lens to be captured by the camera lens,
and we'd like the image formed by the camera lens to take up the whole camera sensor.

The objective focal length can be calculated as the tube lens focal length it's designed for divided by its 
magification, so in this case 40mm.

From that we can calculate the exit pupil diameter as 2 x Objective Focal Length x Objective NA = 9.6mm
So our camera's lens diameter should be a little more than that.

I'd like to use an IMX577 or similar '1/2.3"' sensor, which is actually about 7.5mm on the diagonal.
These have a crop factor of about 5.6x so a 35mm lens would be a 200mm equivalent.

35mm f/2.4 would be a \

[lens](https://www.aliexpress.com/item/1005008649594559.html)

https://www.edmundoptics.com.au/knowledge-center/application-notes/microscopy/using-tube-lenses-with-infinity-corrected-objectives/

https://evidentscientific.com/en/learn/microscope/terms/feature15

Tube lens needs to be bigger than this to prevent the image from hanging out the 
sides of the lens.

Sensor is probably 1/2.3" which is actually about 7.5mm on the diagonal.
A 1/2.3" sensor has a crop factor of about 5.6x so a 35mm lens is a
200mm equivalent.  I don't really mind if there's a bit of a vignette since
I can crop in software so 25mm might also be okay.

These lenses have about a 10mm pupil so as long as they are mounted close
to the objective they should be okay.
There's also C-mount lenses with much bigger front elements.

First step was obtaining a new lens.
I'm still trying to keep this project relatively cheap, so 
I grabbed an inexpensive 
[5x/0.12](https://www.ebay.com.au/itm/188537144566) lens from Ebay.

```
Plan
5x/0.12
∞/- f200
```

It's got an RMS thread so will work with my existing adaptors and stuff
but uses










Th

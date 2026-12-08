---
title: Tiny Zoo (Part 2) 
summary: Jetson Nano & Infinity-Corrected Lenses
layout: article
date: '2026-12-08'
tags:
  - robots
  - maths
uses_mathjax: 3
---

Some updates to [Tiny Zoo](/art/tiny-zoo/) ...

## Another cool related project

I'll be talking about
[Tiny Zoo at Everything Open 2027](https://2027.everythingopen.au/schedule/presentation/18/)
and it just so happens that
[Vik Olliver will be there to talk](https://2027.everythingopen.au/news/keynote-vik-olliver/)
about [RepRapMicron](https://reprap.org/wiki/RepRapMicron)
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

More on this later.

## Optics

Tiny Zoo's original optics were a bit disappointing so I figured it was 
worth considering an upgrade.  Modern microscopes use 
[Infinity Corrected Optics](https://en.wikipedia.org/wiki/Objective_%28optics%29#Mechanical_tube_length)
which are a bit confusing so this is an attempt to
understand it by explaining it.

![new camera](img/new-camera.jpg)
*the new camera and lens*

The first step was to grab an inexpensive [5x/0.12](https://www.ebay.com.au/itm/188537144566)
lens from vendor [micrographix on Ebay](https://www.ebay.com.au/str/micrographix).

The new lens is labelled:

* `Plan`: The lens is corrected for curvature, so the image stays in focus to the edge.
* `5x/0.12`: The magnification and numerical aperture
* `∞/-`: This lens is an infinity corrected lens, and isn't designed for a glass cover slip
* `f200`: This lens's field of view matches a 200mm camera lens *on a 35mm camera*.

### Infinity Corrected (and Beyond!)

"Infinity Corrected" means that rather than forming an image 160 -
180mm away like a normal microscope objective, light from a given point
comes out of the lens in parallel rays, so just as if the point was
infinitely far away.  This light doesn't *converge* to form an image
**BUT** light from different points still comes out in very slightly
different directions, which is how our camera can separate it all out again to
form an image.

In a normal microscope, a lens called the "tube lens"
(because it's in the tube) then bends that light
to converge into an image on its way to the eyepiece.
We're using a camera instead, so there's no tube lens as such,
we just have a camera with a lens focused at infinity.

Now, this part is a bit confusing because all sorts of different things are being
measured in millimeters.  The lens says "f200" on it, which means it is designed for
use with a camera lens with a [field of view](https://en.wikipedia.org/wiki/Angle_of_view_%28photography%29)
equivalant to a 35mm camera with a 200mm focal length lens.
This is quite a long telephoto lens, so quite a narrow field of view.

### Camera Lens

We'll be using the
[same IMX577 camera as previously](/art/waveshare-imx577-camera-python/)
the sensor of which has about a 7.6mm diagonal.  A 35mm camera has a diagonal
of about 43.3mm[^1], so we say our lens has a
["crop factor"](https://en.wikipedia.org/wiki/Crop_factor) of 43.3 / 7.6 = 5.7.

#### Field of View

When we're working out fields of view for a lens we multiply its actual
focal length by the crop factor to get its
"[35mm equivalent focal length](https://en.wikipedia.org/wiki/35_mm_equivalent_focal_length)".

[^1]: 35mm is the width of the film, including sprocket holes, not the size of
     the image, which is 36mm x 24mm 

By confusing happenstance, 200 / 5.7 = 35, so to get the same field of view that the
objective is designed for, we're shopping for a 35mm focal length lens.

We could probably also get away with a 25mm lens if we don't mind a bit of vignetting,
or a 50mm lens if we don't mind losing some of the image (and we'd get a slightly
better magnification overall).  But 35mm lenses are widely available, so let's go with that.

#### Aperture

We also have to consider the "exit pupil", which is the width of the light coming out
the back of the objective.
We estimate this directly from measuring the back of the lens, or 
[calculate](https://www.edmundoptics.com.au/knowledge-center/application-notes/microscopy/using-tube-lenses-with-infinity-corrected-objectives/) it as:

`$ P = 2 × F N / M $`

* `$P$`: Exit Pupil Diameter
* `$F$`: Tube lens length the objective is designed for (200)
* `$N$`: Objective "Numerical Aperture" (0.12)
* `$M$`: Objective Magnification (5)

This works out to 9.6mm, so we need our camera lens diameter to be bigger than this.

The [35mm f/2.4 lens I found](https://www.aliexpress.com/item/1005008649594559.html)
has an aperture of 35mm/2.4 = 14.6mm, so this isn't a problem.

![35mm lens](img/lens-35mm.png)
*the 35mm lens I'm using*

Also the light coming out of the back of the objective from different parts of the
sample diverges just slightly,
so we'll need to keep the camera lens close to the objective.  We can work out this
limit by using the field of view of the objective:
[about 12.3⁰ for a 200mm equivalent lens](https://en.wikipedia.org/wiki/Angle_of_view_%28photography%29#Common_lens_angles_of_view)
so our most extreme edges of our light will be diverging at +/- 6.15⁰ and we can 
calculate that given the exit pupil of the objective and the aperture size of the camara
lens, they can be at most 23.3mm apart to avoid vignetting.

It's an M12 lens, so to fit it to our CS mount camera we can either buy or print a
little adaptor plate.  I went this route because I think the next camera I buy for this 
project will probably be an M12 mount rather than the comparitively enormous CS mount,
and M12 lenses are easy to set to infinity[^2] focus: just point the camera out the window and
gently screw the lens in until the distant horizon is in focus.

### Other lenses

CS mount lenses are available with [larger apertures](https://www.ebay.com.au/itm/147257106438) 
though, so if this distance limitation proves to be a problem there's a potential solution.
As it is, I printed a mount which attaches the objective and the camera lens to the clamp on 
Tiny Zoo's axis with a spacing of only about 10mm.  

The new lens seems quite a bit "sharper", which means we can hopefully zoom further
into the image.  The depth of field is very shallow.  If I want to increase the 
overall magnification, I think rather than increase the magnification of the microscope
objective I'd be better off finding a longer (bigger focal length) 
camera lens until we reach the optical limit of the objective.  Zooming in to the image,
basically.

[^2]: What is this, infinity for ants?  Fine, go point it at [Sirius](https://www.britannica.com/place/Sirius-star) then!

## Advanced Kinematics

I've made a start on planning a new [polynomial trajectory](/art/smooth-move-taming-trajectories-with-polynomials/)
controller [on codeberg as "Tiny XYZ"](https://codeberg.org/nickzoic/tiny-xyz) and ordered some parts to build
it with so stay tuned ... an RPi Pico 2 prototype is under construction.

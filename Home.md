![Logo](http://gmic.eu/img/logo4.jpg)

## INTRODUCTION

[**G'MIC**](http://gmic.eu) is an open and full-featured framework for image processing, providing several different user interfaces to convert/manipulate/filter/visualize generic image datasets, from 1d scalar signals to 3d+t sequences of multi-spectral volumetric images.

[**G'MIC**](http://gmic.eu) provides a serious tool for image processing along with flexibility for creative applications.  It has a very lightweight core that is mature code and comes with a complete set of manipulation and filter commands which operate on a stack of images.

There is a [[FAQ]] page, and a [[Jargon]] page you may find useful.

__BACKGROUND__

Built by [scientists](https://tschumperle.users.greyc.fr/software.php) to implement novel and complex image processing algorithms via its compact, extensible script language, it has a large library of useful algorithms for many applications.  In addition it includes research software for technical papers and many contributed scripts.  It has an active and friendly user-group on [Flickr](http://www.flickr.com/groups/gmic/discuss/) and is closely aligned with GIMP due to its [plugin](http://gmic.eu/gimp.shtml).

![](http://gmic.eu/img/gmicky_deevad220.jpg)

The mathematical and transform engine of [**G'MIC**](http://gmic.eu) operates on [CImg](http://cimg.eu) data, usually in-memory, 32 bits float-precision arrays.  It is optimised for 2d and 3d operations including animations and interactivity, it has functions for text handling, linear algebra, programming logic and other utilities.

It is very strong on multi-spectral images and tensor fields as it was built primarily for PDE work, e.g. de-noising of 3d+time medical imaging including diffusion tensor.  Because the Transforms and functions work on dense arrays it is not so strong with larger than memory images or algorithms involving sparsity e.g. in patch-space.

__USE CASE__

Together the [command line](http://gmic.eu/tutorial/basics.shtml) and the [GIMP plug-in](http://gmic.eu/gimp.shtml) provide visualisation and quick interaction with the stack of images, this and the speed and maturity of code makes it ideal for scripting prototypes.
It reads the usual file formats ** can can be incorporated in batch scripts, or called by other programs via the C-API.

---

# WIKI CONTENTS

## 1. Technical documentation

### G'MIC script language

* [[What does the G'MIC language look like?]]
* [[About the image stack]]
* [[Images and formats]]
* [[Custom commands]]
* [[Using commands arguments and variables]]
* [[Managing 3d vector objects]]
* [[Multi threading commands]]
* [[Tips and curiosities]]
* [[Processing many files]]

### Interface: command line tool 'gmic'

* [[Introduction to the G'MIC command line tool 'gmic']]

### Interface: plug-in for GIMP

* [[The command line behind the Gimp plug-in]]
* [[How to create a custom filter in the G’mic plug-in]]
* [[Making better custom filters]]

### Interface: C++ library
* [[G'MIC as a C++ 32bit float image processing library]]

### Other integration
* [[G'MIC in Nautilus]]

### Applications

* [[Developing raw images with G'MIC]]
* [[COMMANDS inpaint and inpaint_flow]]

## 2. Artistic & filter tutorials

* [[TKs Animated Objects]]
* [[2D to 3D image conversion]]

## 3. Other languages

* [Wiki pages in French.](https://github.com/dtschump/gmic-community/wiki/Home_fr)

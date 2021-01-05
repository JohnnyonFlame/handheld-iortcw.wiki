There are lots of devices with a different range of controller layouts, and plenty of different distributions for OGA-Clones and other handhelds, and thus it is interesting to open up a conversation about contributing support.

If you want to contribute a layout image, you can use the following template in order to create the layout asset:

![template](https://i.imgur.com/tMhN6qY.png)

The resulting image will be a fullscreen 640x480 *transparent* image that fits on the empty space, e.g.:

![example](https://i.imgur.com/Hta6t4c.png)

Other contributions, such as ports to different handhelds, distributions, toolchains and [controller layout configuration files](../blob/master/SP/assets/defaults/rg351_default.cfg) can be done by opening a PR. You can use [this script](../blob/master/SP/make-arkos.sh) as a reference on how to setup a deployed zip file with the necessary data.
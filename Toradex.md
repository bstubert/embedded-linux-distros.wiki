# Toradex BSP kirkstone-6.x.y

We want to build an embedded Linux image for the Verdin iMX8M Plus board with Yocto 4.0 (Kirkstone). The Linux image shall build Qt 6.5 with the meta-qt6 layer.

## Converting from repo to kas configuration

We follow the instructions [Setting Up Yocto Projects with kas](https://embeddeduse.com/2022/06/24/setting-up-yocto-projects-with-kas/) to convert the repo manifest provided by Toradex into a kas configuration file. The page [Build a Reference Image with Yocto Project/OpenEmbedded](https://developer.toradex.com/linux-bsp/os-development/build-yocto/build-a-reference-image-with-yocto-projectopenembedded/#first-time-configuration) describes how to build the BSP with repo. We base the build on BSP version 6.1.0.

    $ repo init -u git://git.toradex.com/toradex-manifest.git -b refs/tags/6.1.0 -m tdxref/default.xml

Interestingly, the Toradex BSP 6.x still uses meta-qt5 and not meta-qt6. The kas configuration file can be found in [verdin-imx8mp-6.1.0.yml](https://raw.githubusercontent.com/bstubert/embedded-linux-distros/main/yocto-4.0/toradex/verdin-imx8mp-6.1.0.yml). Here are the commands for the kas build:

    $ mkdir work-yocto-4.0
    $ cd work-yocto-4.0
    $ export KAS_BUILD_DIR=$PWD/build-verdin-imx8mp
    $ kas-container build ../embedded-linux-distros/yocto-4.0/toradex/verdin-imx8mp-6.1.0.yml

## Creating Our Own Image

Our image should be usable with BSPs from other vendors without change.

We know that the image `meta-toradex-demos/recipes-images/imagestdx-reference-multimedia-image.bb` builds fine. We take this as the basis and transform it into our own image recipe `recipes-images/images/smart-hmi-platform-image.bb`. We do the complete transformation in the layer `meta-toradex-demos`. We remove unnecessary recipes from the layer. Once done, we rename `meta-toradex-demos` into `meta-embeddeduse` and build this layer from scratch.

### The Initial Image Recipe

We copy `tdx-reference-multimedia-image.bb` from `meta-toradex-demos` into `recipes-images/images/smart-hmi-platform-image.bb`, change `SUMMARY` and `DESCRIPTION` to our wishes, remove the `colibri` overrides of `APP_LAUNCH_WAYLAND` and remove all assignments to `APP_LAUNCH_X11`, See commit 1bb18bb1 in `meta-embeddeduse`.



### Defining Our Own Package Groups

Next we replace all Toradex-specific `packagegroup*tdx*` with our own ones. Here is our todo list:

    packagegroup-base-tdx-cli
    packagegroup-machine-tdx-cli
    packagegroup-tdx-cli
    packagegroup-tdx-graphical
    packagegroup-tdx-qt5
    packagegroup-wifi-fw-tdx-cli
    packagegroup-wifi-tdx-cli




# Toradex BSP kirkstone-6.x.y

We want to build an embedded Linux image for the Verdin iMX8M Plus board with Yocto 4.0 (Kirkstone). The Linux image shall build Qt 6.5 with the meta-qt6 layer.

We follow the instructions [Setting Up Yocto Projects with kas](https://embeddeduse.com/2022/06/24/setting-up-yocto-projects-with-kas/) to convert the repo manifest provided by Toradex into a kas configuration file. The page [Build a Reference Image with Yocto Project/OpenEmbedded](https://developer.toradex.com/linux-bsp/os-development/build-yocto/build-a-reference-image-with-yocto-projectopenembedded/#first-time-configuration) describes how to build the BSP with repo. We base the build on BSP version 6.1.0.

    $ repo init -u git://git.toradex.com/toradex-manifest.git -b refs/tags/6.1.0 -m tdxref/default.xml

Interestingly, the Toradex BSP 6.x still uses meta-qt5 and not meta-qt6. The kas configuration file can be found in [verdin-imx8mp-6.1.0.yml](https://raw.githubusercontent.com/bstubert/embedded-linux-distros/main/yocto-4.0/toradex/verdin-imx8mp-6.1.0.yml). Here are the commands for the kas build:

    $ mkdir work-yocto-4.0
    $ cd work-yocto-4.0
    $ export KAS_BUILD_DIR=$PWD/build-verdin-imx8mp
    $ kas-container build ../embedded-linux-distros/yocto-4.0/toradex/verdin-imx8mp-6.1.0.yml

The build fails with a fetcher error for the repositories `libdrm-imx.git` and `wayland-protocols-imx.git`, because the server source.codeaurora.org was shut down on 31 March 2023. Both repos are now hosted on the [nxp-imx server](https://github.com/nxp-imx/). We temporarily add the files `layers/meta-toradex-demos/recipes-graphics/wayland/wayland-protocols_%.imx.bbappend` 

    SRC_URI = "git://git@github.com/nxp-imx/wayland-protocols-imx.git;protocol=https;branch=wayland-protocols-imx-1.25"
    SRCREV = "a104fb66d1b899dc04077422c2204638675ee4a6"

and `layers/meta-toradex-demos/recipes-graphics/drm/libdrm_%.imx.bbappend`

    IMX_LIBDRM_SRC = "git://git@github.com/nxp-imx/libdrm-imx.git;protocol=https;nobranch=1"
    SRCREV = "063bd699054866852ae182d2b31d4d3e7eae4f03"

We will eventually move these two `.bbappend` files to our own layer `meta-embeddeduse`, because we should never modify existing layers.










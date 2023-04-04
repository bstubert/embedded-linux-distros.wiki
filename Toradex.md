# Toradex BSP kirkstone-6.x.y

We want to build an embedded Linux image for the Verdin iMX8M Plus board with Yocto 4.0 (Kirkstone). The Linux image shall build Qt 6.5 with the meta-qt6 layer.

We follow the instructions [Setting Up Yocto Projects with kas](https://embeddeduse.com/2022/06/24/setting-up-yocto-projects-with-kas/) to convert the repo manifest provided by Toradex into a kas configuration file. The page [Build a Reference Image with Yocto Project/OpenEmbedded](https://developer.toradex.com/linux-bsp/os-development/build-yocto/build-a-reference-image-with-yocto-projectopenembedded/#first-time-configuration) describes how to build the BSP with repo. We base the build on BSP version 6.1.0.

    $ repo init -u git://git.toradex.com/toradex-manifest.git -b refs/tags/6.1.0 -m tdxref/default.xml

Interestingly, the Toradex BSP 6.x still uses meta-qt5 and not meta-qt6. The kas configuration file can be found in [verdin-imx8mp-6.1.0.yml](https://raw.githubusercontent.com/bstubert/embedded-linux-distros/main/yocto-4.0/toradex/verdin-imx8mp-6.1.0.yml). Here are the commands for the kas build:

    $ mkdir work-yocto-4.0
    $ cd work-yocto-4.0
    $ export KAS_BUILD_DIR=$PWD/build-verdin-imx8mp
    $ kas-container build ../embedded-linux-distros/yocto-4.0/toradex/verdin-imx8mp-6.1.0.yml

## Build Failures

### Fetcher Failure for libdrm-imx and wayland-protocols-imx

The build fails with a fetcher error for the repositories `libdrm-imx.git` and `wayland-protocols-imx.git` (both from `meta-freescale` layer), because the server source.codeaurora.org was shut down on 31 March 2023. Both repos are now hosted on the [nxp-imx server](https://github.com/nxp-imx/). We temporarily add the files `layers/meta-toradex-demos/recipes-graphics/wayland/wayland-protocols_%.imx.bbappend` 

    SRC_URI = "git://git@github.com/nxp-imx/wayland-protocols-imx.git;protocol=https;branch=wayland-protocols-imx-1.25"
    SRCREV = "a104fb66d1b899dc04077422c2204638675ee4a6"

and `layers/meta-toradex-demos/recipes-graphics/drm/libdrm_%.imx.bbappend`

    IMX_LIBDRM_SRC = "git://git@github.com/nxp-imx/libdrm-imx.git;protocol=https;nobranch=1"
    SRCREV = "063bd699054866852ae182d2b31d4d3e7eae4f03"

We will eventually move these two `.bbappend` files to our own layer `meta-embeddeduse`, because we should never modify existing layers.

### Fetcher and Installation Failure for isp-imx

Building the recipe `meta-freescale/recipes-bsp/isp-imx/isp-imx_4.2.2.19.0.bb` fails with this error:

    File: '/work/downloads/isp-imx-4.2.2.19.0.bin' has md5 checksum '01f83394df91091f414f122c339c02bc' when 'd0350ad40df96a84efc4802975f92c91' was expected
    File: '/work/downloads/isp-imx-4.2.2.19.0.bin' has sha256 checksum 'ab65a413f397230010266579df570beac5fde4af430e31fc251d7cf7c8fa2232' when '5544aef41546906bc4999de1980e4706cf241c93732633efde57b018ac4863c3' was expected
    If this change is expected (e.g. you have upgraded to a new version without updating the checksums) then you can use these lines within the recipe:
    SRC_URI[sha256sum] = "ab65a413f397230010266579df570beac5fde4af430e31fc251d7cf7c8fa2232"

This failure might be caused by the earlier failure for `libdrm-imx`. We temporarily add the file `layers/meta-toradex-demos/recipes-bsp/isp-imx/isp-imx_%.bbappend`

    SRC_URI[md5sum] = "01f83394df91091f414f122c339c02bc"
    SRC_URI[sha256sum] = "ab65a413f397230010266579df570beac5fde4af430e31fc251d7cf7c8fa2232"

Again, we will eventually move the `.bbappend` file to our own layer `meta-embeddeduse`.

The install task for `isp-imx` fails as well.

    | DEBUG: Executing shell function do_install
    | cp: cannot stat '/build/tmp/work/cortexa53-mx8mp-tdx-linux/isp-imx/4.2.2.19.0-r0/build/generated/release/bin/*2775*': No such file or directory

For the moment, we comment out the offending line in `do_install` of `layers/meta-freescale/recipes-bsp/isp-imx/isp-imx_4.2.2.19.0.bb`. It is not even clear whether we need the `isp-imx` package (an [Image Signal Processor](https://www.verisilicon.com/en/IPPortfolio/VivanteISPIP)).

    cp -r ${B}/generated/release/bin/*_test ${D}/opt/imx8-isp/bin
    # cp -r ${B}/generated/release/bin/*2775* ${D}/opt/imx8-isp/bin
    cp -r ${B}/generated/release/bin/*.xml ${D}/opt/imx8-isp/bin


## Creating Our Own Image

Our image should be usable with BSPs from other vendors without change.

### The Initial Image Recipe

We copy `tdx-reference-multimedia-image.bb` from `meta-toradex-demos` into `recipes-images/images/smart-hmi-platform-image.bb`, change `SUMMARY` and `DESCRIPTION` to our wishes, remove the `colibri` overrides of `APP_LAUNCH_WAYLAND` and remove all assignments to `APP_LAUNCH_X11`, See commit 1bb18bb1 in `meta-embeddeduse`.

We add the repo `meta-embeddeduse` to the kas configuration file and change the target/image name to `smart-hmi-platform-image`. See commit eeaa5400 in `embedded-linux-distros`.

The build fails with this error:

    ERROR: ParseError at /build/../work/layers/meta-embeddeduse/recipes-images/images/smart-hmi-platform-image.bb:1: Could not include required file tdx-reference-minimal-image.bb

As we need to get rid of `tdx-reference-minimal-image.bb` anyway, we merge its contents into `smart-hmi-platform-image.bb` (see e87c51c6).

### Fixing the Temporary Changes

We made some temporary changes to the `meta-freescale` both directly and indirectly through `.bbappend` files in `meta-toradex-demos`. We must make these changes permanent in the layer `meta-embeddeduse`. Remember: We never change existing layers. This is an application of the open-closed principle.



### Defining Our Own Package Groups

Next we replace all Toradex-specific `packagegroup*tdx*` with our own ones. Here is our todo list:

    packagegroup-base-tdx-cli
    packagegroup-machine-tdx-cli
    packagegroup-tdx-cli
    packagegroup-tdx-graphical
    packagegroup-tdx-qt5
    packagegroup-wifi-fw-tdx-cli
    packagegroup-wifi-tdx-cli




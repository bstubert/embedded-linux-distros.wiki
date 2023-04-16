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


## [Reference Image: Verdin iMX8M Plus, Yocto 4.0, Qt 5.15](https://github.com/bstubert/embedded-linux-distros/wiki/Reference-Image:-Verdin-iMX8M-Plus,-Yocto-4.0,-Qt-5.15)

## [Reference Image: Verdin iMX8M Plus, Yocto 4.0, Qt 6.5](https://github.com/bstubert/embedded-linux-distros/wiki/Reference-Image:-Verdin-iMX8M-Plus,-Yocto-4.0,-Qt-6.5)

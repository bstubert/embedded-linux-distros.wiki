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

### Copying recipes from meta-toradex-demos

We copy the image recipes and packagroups from `meta-toradex-demos` to `meta-embeddeduse`.

    $ cd work-yocto-4.0/layers
    $ mkdir -p meta-embeddeduse/recipes-images/images
    $ cp meta-toradex-demos/recipes-images/images/* meta-embeddeduse/recipes-images/images

We rename `tdx-reference-multimedia-image.bb` to `smart-hmi-platform-image.bb`. We change the summary, description and image name in `smart-hmi-platform-image.bb`:

    SUMMARY = "Smart HMI Platform"
    DESCRIPTION = "Embedded Linux image for smart HMI platform based on Qt 6"
    export IMAGE_BASENAME = "Smart-HMI-Platform"

In the kas configuration `verdin-imx8mp-6.1.0.yml`, we change the target to the new image name:

    target: smart-hmi-platform-image

We remove `meta-toradex-demos` from the `repos` list and add `meta-embeddeduse` as a local repository:

    meta-embeddeduse:
        path: "layers/meta-embeddeduse"

The build fails, because the class `toradex-mirrors.bbclass` doesn't exist. This class is inherited in `local.conf` defined in the kas configuration. We copy the class:

    $ cp meta-toradex-demos/classes/toradex-mirrors.bbclass meta-embeddeduse/classes

The build fails with this error:

    ERROR: Nothing RPROVIDES 'timestamp-service' (but /build/../work/layers/meta-embeddeduse/recipes-images/images/smart-hmi-platform-image.bb RDEPENDS on or otherwise requires it)

`timestamp-service` provides a poor man's RTC using timestamps. It is included by `tdx-reference-minimal-image.bb`. We leave it in the image for the moment, as it's not clear whether and how we can do without it.

    $ mkdir -p meta-embeddeduse/recipes-core/systemd/
    $ cp -r meta-toradex-demos/recipes-core/systemd/timestamp-service* meta-embeddeduse/recipes-core/systemd/

The next build error is

    ERROR: Nothing RPROVIDES 'wayland-qtdemo-launch-cinematicexperience' (but /build/../work/layers/meta-embeddeduse/recipes-images/images/smart-hmi-platform-image.bb RDEPENDS on or otherwise requires it)

`wayland-qtdemo-launch-cinematicexperience` is the Qt application that is started by the Linux image on start-up by default. We will replace it by our own application. For now, we remove all machine-specific overrides of `APP_LAUNCH_WAYLAND` and `APP_LAUNCH_X11` and we assign the empty string to `APP_LAUNCH_WAYLAND` and `APP_LAUNCH_X11`. The image recipe contains the following lines referring to the two.

    APP_LAUNCH_WAYLAND ?= ""
    
    APP_LAUNCH_X11 ?= ""
    
    IMAGE_INSTALL += " \
        ${@bb.utils.contains('DISTRO_FEATURES', 'wayland', \
                             '${APP_LAUNCH_WAYLAND}', '', d)} \
        ${@bb.utils.contains('DISTRO_FEATURES', 'x11 wayland', \
                             'weston-xwayland xterm', \
           bb.utils.contains('DISTRO_FEATURES', 'x11', '${APP_LAUNCH_X11}', '', d), d)} \

If we comment out one of `APP_LAUNCH_WAYLAND` or `APP_LAUNCH_X11`, we get an expansion error. So, that's not the way to go.

The build fails with error messages similar to the following for some packages:

    ERROR: Nothing RPROVIDES 'gpicview' (but /build/../work/layers/meta-embeddeduse/recipes-images/images/smart-hmi-platform-image.bb RDEPENDS on or otherwise requires it)

 - We remove `gpicview`, `media-files` from `smart-hmi-platform-image.bb`.
 - We remove `packagegroup-dotnet-deps`, `mmc-utils-cos`, `cpuburn-a53`, `tdx-oak-sensors`, `serial-test`, `hostapd-example` from `packagegroup-tdx-cli.bb`
 - We remove `clpeak` from `packagegroup-tdx-graphical.bb`

All these packages are added by the `meta-toradex-demos` layers. As none of them is necessary for the image, we remove them.

The Yocto build gets past the parsing-recipes stage and builds the image successfully.

### Adding Our Own Application

We add the recipe `cuteradio_1.0.bb` - a simple Internet radio app - to `recipes-apps/radio`. We add `cuteradio` to `IMAGE_INSTALL` in `smart-hmi-platform-image.bb` and remove all lines containing `APP_LAUNCH_WAYLAND` or `APP_LAUNCH_X11`. We add the packages `weston`, `weston-xwayland` and `xterm` directly to `IMAGE_INSTALL`.

The configure step of `cuteradio_1.0.bb` fails with 

    | CMake Error at /build/tmp/work/cortexa53-tdx-linux/cuteradio/1.0+gitAUTOINC-r0/recipe-sysroot/usr/lib/cmake/Qt5Multimedia/Qt5MultimediaConfig.cmake:31 (message):
    |   The imported target "Qt5::Multimedia" references the file
    | 
    |      "/build/tmp/work/cortexa53-tdx-linux/cuteradio/1.0+gitAUTOINC-r0/recipe-sysroot/usr/lib/plugins/videoimx6vivantevideonode"
    | 
    |   but this file does not exist.     Possible reasons include:
    | 
    |   * The file was deleted, renamed, or moved to another location.
    | 
    |   * An install or uninstall procedure did not complete successfully.
    | 
    |   * The installation package was faulty and contained
    | 
    |      "/build/tmp/work/cortexa53-tdx-linux/cuteradio/1.0+gitAUTOINC+1955b0c832-r0/recipe-sysroot/usr/lib/cmake/Qt5Multimedia/Qt5Multimedia_QSGVivanteVideoNodeFactory.cmake"
    | 
    |   but not all the files it references.
    | 
    | Call Stack (most recent call first):
    |   /build/tmp/work/cortexa53-tdx-linux/cuteradio/1.0+gitAUTOINC+1955b0c832-r0/recipe-sysroot/usr/lib/cmake/Qt5Multimedia/Qt5MultimediaConfig.cmake:236 (_qt5_Multimedia_check_file_exists)
    |   /build/tmp/work/cortexa53-tdx-linux/cuteradio/1.0+gitAUTOINC+1955b0c832-r0/recipe-sysroot/usr/lib/cmake/Qt5Multimedia/Qt5Multimedia_QSGVivanteVideoNodeFactory.cmake:5 (_populate_Multimedia_plugin_properties)
    |   /build/tmp/work/cortexa53-tdx-linux/cuteradio/1.0+gitAUTOINC+1955b0c832-r0/recipe-sysroot/usr/lib/cmake/Qt5Multimedia/Qt5MultimediaConfig.cmake:245 (include)
    |   CMakeLists.txt:23 (find_package)
    | 
    | 
    | -- Configuring incomplete, errors occurred!
    | See also "/build/tmp/work/cortexa53-tdx-linux/cuteradio/1.0+gitAUTOINC+1955b0c832-r0/build/CMakeFiles/CMakeOutput.log".
    | WARNING: exit code 1 from a shell command.
    ERROR: Task (/build/../work/layers/meta-embeddeduse/recipes-apps/radio/cuteradio_1.0.bb:do_configure) failed with exit code '1

`Qt5MultimediaConfig.cmake:245` includes the plugin target `Qt5Multimedia_QSGVivanteVideoNodeFactory.cmake`. The plugin targets are collected in lines 223-229:

    # In Qt 5.15 the glob pattern was relaxed to also catch plugins not literally named Plugin.
    # Define QT5_STRICT_PLUGIN_GLOB or ModuleName_STRICT_PLUGIN_GLOB to revert to old behavior.
    if (QT5_STRICT_PLUGIN_GLOB OR Qt5Multimedia_STRICT_PLUGIN_GLOB)
        file(GLOB pluginTargets "${CMAKE_CURRENT_LIST_DIR}/Qt5Multimedia_*Plugin.cmake")
    else()
        file(GLOB pluginTargets "${CMAKE_CURRENT_LIST_DIR}/Qt5Multimedia_*.cmake")
    endif()

It seems that both `QT5_STRICT_PLUGIN_GLOB` and `Qt5Multimedia_STRICT_PLUGIN_GLOB` are false. Hence, the build uses the relaxed plugin detection. This adds `Qt5Multimedia_QSGVivanteVideoNodeFactory.cmake` as a plugin target. This breaks the build. The issue [CMake configure using QtQuick fails because plugin detection was relaxed in Qt 5.15](https://github.com/meta-qt5/meta-qt5/issues/365) of `meta-qt5` deals with the same problem. The `.bbappend` file given there as a workaround will not fix our problem. The `Qt5Multimedia*.cmake` exported by `qtmultimedia` and used by `cuteradio` are identical.

A more likely workaround would be to set `QT5_STRICT_PLUGIN_GLOB` or `Qt5Multimedia_STRICT_PLUGIN_GLOB` to true to avoid the relaxed plugin matching. There is an alternative, which is already used for the non-existing plugin target `videoeglvideonode` in `meta-qt5/recipes-qt/qt5/qtmultimedia_git.bb`:

    # Temporary work around for Qt5MultimediaConfig.cmake referencing non-existent videoeglvideonode directory
    do_install:append() {
        install -d ${D}${OE_QMAKE_PATH_PLUGINS}/videoeglvideonode
    }
    FILES:${PN} += "${OE_QMAKE_PATH_PLUGINS}/videoeglvideonode"

We add similar lines to `qt5-layer/recipes-qt/qt5/qtmultimedia_%.bbappend` in our layer.

    do_install:append() {
        install -d ${D}${OE_QMAKE_PATH_PLUGINS}/videoimx6vivantevideonode
    }
    FILES:${PN} += "${OE_QMAKE_PATH_PLUGINS}/videoimx6vivantevideonode"

The build is successful.

We copy the subdirectory `recipes-graphics/wayland-app-launch` from the `meta-toradex-demos` to `meta-embeddeduse`. We remove the files `wayland-qtdemo-launch-analogclock_1.0.bb`, `wayland-qtdemo-launch-qtsmarthome_1.0.bb` and `wayland-qtdemo-launch-cinematicexperience_1.0.bb`. We create the file `wayland-cuteradio_1.0.bb` with the following content:

    INITIAL_APP_PKGS ?= "cuteradio"
    APPLICATION_ENVIRONMENT ?= 'QT_QPA_PLATFORM=wayland-egl'
    WAYLAND_APPLICATION ?= "/usr/bin/cuteradio"
    
    require wayland-app-launch.inc

We add `cuteradio` and `wayland-cuteradio` to `IMAGE_INSTALL` in `smart-hmi-platform-image.bb`.

The `wayland-app-launch.service` is installed in the rootfs, but it is not started automatically at power-up. When we start it manually with

    $ systemctl start wayland-app-launch

`cuteradio` starts and plays the radio station. The text for the radio station is missing.

The radio autostarts on power-up, when we add `weston` as an image feature and remove `weston` from `IMAGE_INSTALL`:

    IMAGE_FEATURES += " \
        weston \
    "

We make the texts appear by configuring Qt to use `fontconfig`. We create the file `qt5-layer/recipes-qt/qt5/qtbase_%.bbappend` with this content:

    # Enable fontconfig to get system freetype fonts
    PACKAGECONFIG_FONTS += "fontconfig"


### Upgrading from Qt 5.15.3 to 5.15.7

In the kas configuration, we set the `refspec` of the `meta-qt5` repo to `kirkstone`. This triggers a build of Qt 5.15.7 instead of Qt 5.15.3.

### Mimising and Modularising the Package Groups

We replace all Toradex-specific `packagegroup*tdx*` from `meta-toradex-demos` with our own ones. Here is our todo list:

    packagegroup-base-tdx-cli
    packagegroup-machine-tdx-cli
    packagegroup-tdx-cli
    packagegroup-tdx-graphical
    packagegroup-tdx-qt5
    packagegroup-wifi-fw-tdx-cli
    packagegroup-wifi-tdx-cli

#### packagegroup-tdx-qt5

We rename this package group to `packagegroup-qt-lgpl`, as we want it to provide only Qt modules under LGPL. We don't want any mix with paid or GPL Qt modules. We can have a separate package group for these.

We remove all references to `demos` packages. We remove machine-specific overrides. We remove all packages not under LGPL-3.0 from the list `RRECOMMENDS:${PN}-libs`. We remove Qt packages under LGPL-3.0 that are not needed in typical smart HMIs. We can add these packages when needed. This leaves us with the following Qt modules:

    qtbase
    qtconnectivity
    qtdeclarative
    qtgraphicaleffects
    qtimageformats
    qtmultimedia
    qtquickcontrols2
    qtremoteobjects
    qtsensors
    qtserialbus
    qtserialport
    qtsystems
    qttools
    qttranslations
    qtwayland


### Upgrading from meta-qt5 to meta-qt6

#### Preparations

The Qt6 version of `cuteradio` can be found in the `main` branch of the `cuteradio-apps` repo. The Qt5 version is now in the `qt5` branch.

We change the repo entry for `meta-qt5` to one for `meta-qt6`:

    meta-qt6:
        url: "https://code.qt.io/yocto/meta-qt6.git"
        refspec: "v6.5.0"
        path: "layers/meta-qt6"

Note that the versioning scheme changed for `meta-qt6`. The versions are not Yocto versions any more but Qt versions. We can use Qt 6.2 or newer with any Yocto 3.1 or newer. See my post [Compatibility between Yocto and Qt 6 Versions](https://embeddeduse.com/2023/02/04/compatibility-between-yocto-and-qt-6-versions/).

#### Parsing Errors

The build fails with an error in `cuteradio_1.0.bb`:

    ERROR: ParseError at /build/../work/layers/meta-embeddeduse/recipes-apps/radio/cuteradio_1.0.bb:9: Could not inherit file classes/cmake_qt5.bbclass

We replace `inherit cmake_qt5` by `inherit qt6-cmake`.

The next build failure is from `smart-hmi-platform-image.bb`:

    ERROR: ParseError at /build/../work/layers/meta-embeddeduse/recipes-images/images/smart-hmi-platform-image.bb:6: Could not inherit file classes/populate_sdk_qt5.bbclass

We replace `inherit populate_sdk_qt5` by `inherit populate_sdk_qt6`.

Next failure:

    ERROR: Nothing RPROVIDES 'qtgraphicaleffects' (but /build/../work/layers/meta-embeddeduse/recipes-images/images/packagegroup-qt-lgpl.bb RDEPENDS on or otherwise requires it)

The module `qtgraphicaleffects` has been removed in Qt 6. So, we remove it from the package list in `packagegroup-qt-lgpl.bb`.

Next failure:

    ERROR: Nothing RPROVIDES 'qtquickcontrols2' (but /build/../work/layers/meta-embeddeduse/recipes-images/images/packagegroup-qt-lgpl.bb RDEPENDS on or otherwise requires it)

`qtquickcontrols2` does not exist as a repo of its own. It is now part of the `qtdeclarative` repo. We remove it from `packagegroup-qt-lgpl.bb`.

Next failure:

    ERROR: Nothing RPROVIDES 'qtsystems' (but /build/../work/layers/meta-embeddeduse/recipes-images/images/packagegroup-qt-lgpl.bb RDEPENDS on or otherwise requires it)

`qtsystems` isn't part of Qt 6. We remove it from `packagegroup-qt-lgpl.bb`.

Next failure:

    ERROR: Nothing PROVIDES 'ffmpeg' (but /build/../work/layers/meta-qt6/recipes-qt/qt6/qtmultimedia_git.bb DEPENDS on or otherwise requires it)
    ffmpeg was skipped: because it has a restricted license 'commercial'. Which is not listed in LICENSE_FLAGS_ACCEPTED

We add 

    LICENSE_FLAGS_ACCEPTED = "commercial_ffmpeg"

to `local.conf` via the kas configuration file (section `local_conf_header`). Note that Qt 6.5 is the first version that uses `ffmpeg` as the default backend of `qtmultimedia` (instead of `gstreamer`). 

At this point, Yocto starts building the Qt 6.5 libraries.

#### Build Errors

Building `libQt6Gui.so.6.5.0` fails with several undefined references to `glX*` symbols originating from `src/gui/opengl/platform/unix/qglxconvenience.cpp`. 


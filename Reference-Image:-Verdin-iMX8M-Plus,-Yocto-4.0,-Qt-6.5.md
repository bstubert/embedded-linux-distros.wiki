# Context

# Building the Image

**NOTE: The build does not work yet.** I am trying to figure it out. This page shows you where I am struggling.

# Preparations

The Qt6 version of `cuteradio` can be found in the `main` branch of the `cuteradio-apps` repo. The Qt5 version is now in the `qt5` branch.

We change the repo entry for `meta-qt5` to one for `meta-qt6`:

    meta-qt6:
        url: "https://code.qt.io/yocto/meta-qt6.git"
        refspec: "v6.5.0"
        path: "layers/meta-qt6"

Note that the versioning scheme changed for `meta-qt6`. The versions are not Yocto versions any more but Qt versions. We can use Qt 6.2 or newer with any Yocto 3.1 or newer. See my post [Compatibility between Yocto and Qt 6 Versions](https://embeddeduse.com/2023/02/04/compatibility-between-yocto-and-qt-6-versions/).

# Alternative 1: Replacing meta-qt5 with meta-qt6

## Parsing Errors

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

## Build Errors

Building `libQt6Gui.so.6.5.0` fails with several undefined references to `glX*` symbols originating from `src/gui/opengl/platform/unix/qglxconvenience.cpp`. 


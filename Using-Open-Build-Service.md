# Using Open Build Service to generate AppImages

This page descibes how to use Open Build Service, particularly [openSUSE Build Service](https://build.opensuse.org/), to generate [AppImage](http://appimage.org/) bundles. An AppImage contains an application and everything it needs to run on various target systems (distributions) that cannot reasonably be expected to come in a recent enough version as part of the default installation of those target systems.

## Introduction

### Purpose of this page

This page is about using Open Build Service to generate AppImages. This is a work in progress. Please contribute to this page in order to eventually turn it into a Howto.

### Current state

AppImages can be built successfully on the public openSUSE build service ([examples](#working-examples)). You are encouraged to try to build AppImages for your own packages using this guide. Feel free to share your thoughts, ideas and experiences with us via [IRC](https://webchat.freenode.net/?channels=appimage). In case you encounter problems, please report an issue, and we'll try to verify and fix it.

### What is Open Build Service

[Open Build Service](http://openbuildservice.org/) is a generic system to build and distribute packages from sources in an automatic, consistent and reproducible way. It allows you to build software for various package formats and distributions. Now it can also build AppImages that run on a variety of distributions.

The [openSUSE Build Service](https://build.opensuse.org/) is the public instance of the Open Build Service (OBS). This infrastructure can can be used for free by open source projects. However, you are not limited to it - you can set up your own Open Build Service instance if you like.

### Differences to other methods of building AppImages

There are different ways to build AppImages. Why is using Open Build Service interesting?

* If you are already using Open Build Service, then _also_ generating an AppImage should be straightforward
* You can use the public [openSUSE Build Service](https://build.opensuse.org/) instance and use the existing infrastructure to build and distribute your AppImage (for open source projects only)
* You can build AppImages in "automatic, consistent and reproducible way". This means that unlike when you build your AppImages on, e.g., Travis CI, where you can pull in arbitrarily changing build dependencies and AppImage ingredients from the net, your builds on Open Build Service can only use build dependencies and AppImage ingredients that have their source code in distribution repositories or on Open Build Service. While this may be a limitation in some cases (e.g., for agile/continuous builds), it means that the build result is much more reproducible
* OBS helps you to keep the ingredients of your AppImage up-to-date all the time using proven distribution methodologies and tool, relieving the person or group providing AppImages from manual work as discussed [here](https://www.youtube.com/watch?v=BrWB2OZ9h2Y)
* OBS automatically builds a new AppImage for you if one if its ingredients is updated on OBS
* OBS automatically signs AppImages using the user's key on OBS
* OBS automatically embeds update information into AppImages to enable binary delta updates using AppImageUpdate. This means that if in a 100 MB AppImage only 1 MB changed between versions, then the user has to download only 1 MB rather than 100 MB

## Setting up an account and a project

This page describes how to use the public [openSUSE Build Service](https://build.opensuse.org/) instance. If you use your own instance, things will probably be similar but may not be identical.

* To set up an account, go to https://build.opensuse.org/ and click on "Sign Up" in the upper-right corner

* Once you have an account, log in using it and click on "Home Project" in the upper-right corner. Every user has a home project. Think if it as a collection of source code packages that you build AppImages (and possibly other types of packages) from. Later on, you can add additional projects, and invite collaborators to them

## Setting up an AppImage target for the project

You need to tell OBS that for all source code packages in your home project you want to generate AppImages. To enable a target for AppImage, you can either use the command line tool `osc meta prj -e ...` or use the OBS web interface:

* Go to your home project
* Click on "Advanced"
* Click on "Meta"
* Copy and paste the `<repository>` tags from the following:

```
<project name="home:probono">
  <title>probono</title>
  <description/>
  <person userid="probono" role="maintainer"/>
  <publish>
    <enable/>
  </publish>
  <repository name="AppImage.arm">
    <path project="home:probono" repository="openSUSE_13.1"/>
    <path project="OBS:AppImage" repository="AppImage.arm"/>
    <arch>armv7l</arch>
    <arch>aarch64</arch>
  </repository>
  <repository name="AppImage">
    <path project="home:probono" repository="openSUSE_13.1"/>
    <path project="OBS:AppImage" repository="AppImage"/>
    <arch>x86_64</arch>
    <arch>i586</arch>
  </repository>
</project>
```
__NOTE:__ The `AppImage.arm` repository is used for the ARM architectures for now. This will possibly change in the future.

Be sure to just insert the `<repository>` tags into your existing file. For AppImage, we need to select one of the build targets that is built in your obs project. In the example above, please make sure to replace `home:probono` with the actual name of the obs project where `appimage.yml` should look for its resources - this can be the current project, and even RPMs created by the same package work as resources for AppImage.
Also check if openSUSE_13.1 is still alive or use something slightly newer instead.

## Use native AppImage build support

In order to build an AppImage you need to provide a file called `appimage.yml`. OBS needs to get all the required resources before building. This is needed in order to be able to track changes and to find out whether a rebuild is needed, and to provide the resources in a secured and reproducible environment without network access.

The `build:` section can be used to define resources which are required to build.
This can be binary packages (currently only rpm) or URLs to any other source control management systems or file. The binary packages listed in the build section get installed to the build  environment, but not extracted into the AppDir.

The packages listed in the ingredients section do not get installed into the build environment but get extracted into the AppDir.

URLs for the supported source control management systems (git, svn, cvs, hg, bzr) get handled via the appimage
source service, which is a part of [obs-service-tar_scm](https://github.com/openSUSE/obs-service-tar_scm). It is downloading the sources and provides them to the build system as directory structure.

(__FIXME:__ not yet implemented) URLs to files get handled via the download_files
source service. It is handy to provide single files to the build.

Scripts can be executed in the form of the script hooks of the `appimage.yml` file.

**Note:** `Recipe` files are **not** supported, anything they can do can be done inside the `script` sections of `appimage.yml`.

Please note: It is optional to either

* create the AppImage root via packages by using the ingredients section. This is useful especially for larger software, because it avoid the need of a
  recompilation and just repackages the content of binary packages.

* create the AppImage root only from source using the scripts. This is useful when you want to avoid to build a binary package first.

Both approaches can also get combined if wanted.

### `appimage.yml` file

Please note that it uses the following environment variables which are provided by the build system:

* `BUILD_SOURCE_DIR`: The absolute directory name where all source files or directories are hosted
* `BUILD_APPDIR`: The directory which will get packaged as AppImage file

#### Most simple example

This `APPIMAGE_NAME` application will get package into an `.AppImage` file just
by installing the `RPM_PACKAGE_NAME`. The binary can get patched automatically
when using the `binpatch: true` option

__Question:__ From which repositories can rpms be installed? Only my own or those of all OBS users? Can additional repositories be added?

```
app: APPIMAGE_NAME
# binpatch: true

ingredients:
  packages:
    - RPM_PACKAGE_NAME
```

#### Simple example building from source

```
app: QtQuickApp

build:
  packages:
    - linuxdeployqt
    - pkgconfig(Qt5Quick)
  git:
    - https://github.com/probonopd/QtQuickApp.git

script:
  - cd $BUILD_SOURCE_DIR/QtQuickApp*
  - qmake-qt5 PREFIX=/usr
  - make INSTALL_ROOT=$BUILD_APPDIR install
  - unset QTDIR; unset QT_PLUGIN_PATH ; unset LD_LIBRARY_PATH
  - linuxdeployqt $BUILD_APPDIR/usr/share/applications/*.desktop -qmldir=$BUILD_SOURCE_DIR/ -bundle-non-qt-libs -verbose=2
  - linuxdeployqt $BUILD_APPDIR/usr/share/applications/*.desktop -qmldir=$BUILD_SOURCE_DIR/ -bundle-non-qt-libs -verbose=2
```

We have to also upload a file called `_service` containing

```
<services>
  <service name="appimage"/>
</services>
```
When trying this on a private OBS instance, please make sure to have `obs-service-appimage` installed. This can be done e.g. on a Leap 42.1 machine with:

```
zypper addrepo http://download.opensuse.org/repositories/openSUSE:Tools/openSUSE_42.1/openSUSE:Tools.repo
zypper ref
zypper in obs-service-appimage 
```

#### Options inside of the build section

Note: you can add multiple items in the sections.
```
build:
  packages:
     - [SINGLE BINARY PACKAGE NAME]

  git:   # can be also svn, cvs, hg, bzr
     - [URL TO SCM REPOSITORY]

  files:
     - [URL TO A RESOURCE]
```

## Inspecting the results

Be sure to download the resulting AppImage from OBS and test it on your target system(s). It is recommended to test at least on the oldest still-supported Ubuntu LTS, the recent Ubuntu, the oldest still-supported openSUSE Leap, possibly he latest openSUSE Tumbleweed, CentOS 7, and the latest Fedora release (although you may to choose to support different target systems).

## Working examples

Feel free to put yours here, too.

* https://build.opensuse.org/package/binaries/home:probono/QtQuickApp?repository=AppImage
* https://build.opensuse.org/package/binaries/home:probono/DSRemote?repository=AppImage
* https://build.opensuse.org/package/binaries/home:probono/Qactus?repository=AppImage
* https://build.opensuse.org/package/binaries/home:probono/leafpad?repository=AppImage

## Continuous builds with GitHub and OBS

If your source code lives on GitHub, then you can set up a mechanism that makes GitHub inform OBS about any changes to the source code, and trigger a rebuild automatically.

A token needs to be generated, this can be done using the `osc` OBS command line client:

```
sudo apt update && sudo apt install osc # or your package manager's equivalent
osc token --create
```

If you have already generated a token in the past, you can show it with

```
osc token
```

On the GitHub project page, click on "Settings", then click on "Integrations & services", then click on "Add service", enter "Obs" and select it. For example, for the https://github.com/probonopd/QtQuickApp/ project go to https://github.com/probonopd/QtQuickApp/settings/installations, and corresponding to https://build.opensuse.org/package/show/home:probono/QtQuickApp entered `home:probono` for the project and `QtQuickApp` for in the Package field, as well as the token generated above in the "Token" field. Please note that you need to supply your own username and project name instead of the one in the example above.

Now, whenever you do a `git push` to my  https://github.com/probonopd/QtQuickApp project, OBS will build it for me.

__Question:__ Is there a way to include the git commit hash and/or tag in the version OBS uses for the AppImage?

## Ideas for next steps

* The generated AppImages could be tested automatically to run on various target systems (e.g., the oldest still-supported LTS versions of the major distributions)
* For AppImages released on OBS by the original application author or group (i.e., "upstream builds"), metadata about successfully built AppImages could be pushed to openDesktop.org, so that they would appear on sites like https://www.linux-appimages.org and https://www.linux-apps.com automatically

>  OBS differentiates between the format of the build recipes and the format of the installed packages. For example, the 'spec' recipe format is used to build 'rpm' packages by calling rpmbuild. In most cases the build result format is the same as the package format used for setting up the build environment, but sometimes the format is different. An example is the 'kiwi' recipe format, which builds products and isos, but uses rpm packages to setup the build process.
>
> OBS currently supports 'rpm', 'deb' (debian), 'arch' as package formats and 'spec', 'dsc', 'kiwi' (both product and appliances), 'arch', 'preinstallimage' and 'simpleimage' as recipe formats.

What would be nice is to see:

> OBS currently supports 'rpm', 'deb' (debian), 'arch', __'AppImage'__ as package formats and 'spec', 'dsc', __'bash script' or '.yml file'__, 'kiwi' (both product and appliances), 'arch', 'preinstallimage' and 'simpleimage' as recipe formats.

## Open questions
* How to make an AppImage when a SPEC file already exists, e.g., https://build.opensuse.org/package/show/home:antonbatenev:tox/qtox-alpha --> (Answer still to be verified - perhaps there is a better way) Clone the existing repository and add a `appimage.yml`

## TODO
* When the dependencies for packages from an `ingredients:` section are resolved, we should show the dependency tree in the log file similar to https://travis-ci.org/probonopd/AppImages/builds/236117828#L898-L991 shows for debs - this would greatly help to understand what gets pulled into the AppDir and why
*  When the dependencies for RPM packages from an `ingredients:` section are resolved, the [`exclude:` key](https://github.com/probonopd/AppImages/blob/master/YML.md#excluding-certain-packages) should be observed (i.e., not only uninstall the packages listed there but assume them to be installed prior to the dependency resolution)
* Set MIME types for `*.AppImage` to octet-stream or something like that on http://download.opensuse.org/repositories/home:/probono/AppImage/ so that the browser doesn't try to display it?
* Fix FUSE setup on Tumbleweed and Tumbleweed Live ISOs so that it works out of the box
* Get the optional `appimaged` daemon into Tumbleweed (e.g., based on https://build.opensuse.org/package/show/OBS:AppImage/appimaged or the [work of marguerite](https://github.com/probonopd/AppImageKit/issues/320)) for a polished out-of-the-box AppImage experience
* Get distributions/desktop environments to handle ELF files that don't have the executable bit set more cleverly when double-clicked (currently they are opened in the text editor on the archiver tool or a completely useless message appears)
* Refine [excludesuselist](https://github.com/probonopd/AppImages/blob/master/excludesuselist) so that basic libraries and binaries do not end up getting bundled when re-packing rpms as AppImages
* Fix [zsync_curl](https://github.com/probonopd/zsync-curl/) (used for AppImageUpdate binary delta updates) to play nicely with download.opensuse.org and its mirrors
* Build a minimal desktop Live ISO that has only a text editor and a browser but otherwise no applications installed, but has a working `appimaged` out-of-the-box. E.g., based on openSUSE LEAP or possibly openSUSE Argon which combines LEAP with recent KDE Neon (if it proves usable)
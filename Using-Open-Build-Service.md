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
* OBS helps you to keep the ingredients of your AppImage up-to-date all the time using proven distribution methodologies and tool, relieving the person or group providing AppImages from manual work as discussed [here](https://fosdem.org/2017/schedule/event/dinosaurs/)
* OBS automatically signs AppImages using the user's key on OBS
* OBS automatically embeds update information into AppImages to enable binary delta updates using AppImageUpdate. This means that if in a 100 MB AppImage only 1 MB changed between versions, then the user has to download only 1 MB rather than 100 MB

## Setting up an account and a project

This page describes how to use the public [openSUSE Build Service](https://build.opensuse.org/) instance. If you use your own instance, things will probably be similar but may not be identical.

* To set up an account, go to https://build.opensuse.org/ and click on "Sign Up" in the upper-right corner. You will be redirected to a registration page on novell.com (which, like [SUSE](https://www.suse.com), belongs to [Micro Focus](https://www.microfocus.com), a less-known company that is in the process of being merged with [HP Enterprise](https://www.hpe.com) - so now you know there's significant corporate backing behind OBS)

* Once you have an account, log in using it and click on "Home Project" in the upper-right corner. Every user has a home project. Think if it as a collection of source code packages that you build AppImages (and possibly other types of packages) from. Later on, you can add additional projects, and invite collaborators to them

## Setting up an AppImage target for the project

You need to tell OBS that for all source code packages in your home project you want to generate AppImages. Currently (March 2017) the AppImage support in OBS is somewhat hidden since it is not ready for prime time yet. So it is not yet in the GUI but can be enabled manually. To enable a target for AppImage, you need to:

* Go to your home project
* Click on "Advanced"
* Click on "Meta"
* Copy and paste the following:

```
<project name="home:YOURUSERNAME">
  <title>YOURUSERNAME</title>
  <description/>
  <person userid="YOURUSERNAME" role="maintainer"/>
  <publish>
    <enable/>
  </publish>
  <repository name="AppImage.42">
    <path project="OBS:AppImage" repository="AppImage.42"/>
    <arch>armv7l</arch>
  </repository>
  <repository name="AppImage">
    <path project="OBS:AppImage" repository="AppImage"/>
    <arch>x86_64</arch>
    <arch>i586</arch>
    <arch>aarch64</arch>
  </repository>
</project>
```
__NOTE:__ The `AppImage.42` repository is used for the `armv7l` architecture for now. This will possibly change in the future.

Be sure to replace `YOURUSERNAME` with your actual user name on OBS.

## Use native AppImage build support

In order to build an AppImage you need to provide a file called `appimage.yml`. Since OBS needs to prepare the build, meaning getting all required resource before 
being able to initiate it. This is needed to track changes and therefore
to find out if a rebuild is needed. Also to provide the resource in a secured
and reproducible environment without network access.

The `build:` section can be used to define resources which are required to build.
This can be binary packages (e.g., rpm, arch or deb files) or URLs to any other
source control management systems or file.

The binary packages listed in the build section get installed to the build 
environment, but not extracted into the AppDir. 
The packages listed in the ingredients section get not installed into the 
build environment (FIXME: not yet true), but get extracted in the AppDir.

URLs for a supported source control management systems (git, svn, cvs, hg, bzr) get handled via the appimage
source service, part of [obs-service-tar_scm](https://github.com/openSUSE/obs-service-tar_scm). It is downloading the sources and provides them to the build system as directory structure.

(__FIXME:__ not yet implemented) URLs to files get handled via the download_files
source service. It is handy to provide single files to the build.

Scripts can be executed in the form of the script hooks of the `appimage.yml` file (recommended; or using a `Recipe` file).

Please note: It is optional to either

* Create the appimage root via packages by using the ingredients section.
  This is esp. useful for larger software, because it avoid the need of a
  recompilation and just repackages the content of binary packages.

* Create the appimage root only from source using the scripts
  This is useful when you want to avoid to build a binary package first.

But both approaches can also get combined if wanted.

### Example appimage.yml file. 

Please note that it uses the following environment variables which are provided
in the build system:

* `BUILD_SOURCE_DIR`: The absolute directory name where all source files or directories are hosted
* `BUILD_APPDIR`: The directory which will get packaged as AppImage file

__Question:__ Could we replace these by some convention, e.g., `BUILD_SOURCE_DIR = ..`` and `BUILD_APPDIR = .`? This is how the meta `Recipe` for deb-to-AppImage conversion currently works.

### Most simple example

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

### Simple example building from source

__FIXME:__ Due to a [bug](https://github.com/probonopd/linuxdeployqt/issues/120), linuxdeployqt depends on `pkgconfig(Qt5Quick)` at the moment.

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

### Options inside of the build section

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

Be sure to download the resulting AppImage from OBS and test it on your target system(s). It is recommended to test at least on the oldest still-supported Ubuntu LTS, the recent Ubuntu, the oldest still-supported openSUSE Leap, the latest openSUSE Tumbleweed, CentOS 7, and the latest Fedora release (although you may to choose to support different target systems).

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

On the GitHub project page, click on "Settings", then click on "Integrations & services", then click on "Add service", enter "Obs" and select it. For example, for the https://github.com/probonopd/QtQuickApp/ project I had to go to https://github.com/probonopd/QtQuickApp/settings/installations, and corresponding to https://build.opensuse.org/package/show/home:probono/QtQuickApp entered `home:probono` for the project and `QtQuickApp` for in the Package field, as well as the token generated above in the "Token" field.

Now, whenever I do a `git push` to my  https://github.com/probonopd/QtQuickApp project, OBS will build it for me.

__Question:__ Is there a way to include the git commit hash and/or tag in the version OBS uses for the AppImage?

## Ideas for next steps

* Fix zsync simlink for AppImageUpdate, https://github.com/openSUSE/obs-build/issues/358
* `armv7l` (Raspberry Pi), `aarch64` (64-bit ARM), and `i686` support
* AppImage support should be made a first-class citizen build target on OBS
* The generated AppImages could be tested automatically to run on various target systems (e.g., the oldest still-supported LTS versions of the major distributions)
* For AppImages released on OBS by the original application author or group (i.e., "upstream builds"), metadata about successfully built AppImages should be pushed to openDesktop.org, so that they would appear on sites like https://www.linux-appimages.org and https://www.linux-apps.com automatically

>  OBS differentiates between the format of the build recipes and the format of the installed packages. For example, the 'spec' recipe format is used to build 'rpm' packages by calling rpmbuild. In most cases the build result format is the same as the package format used for setting up the build environment, but sometimes the format is different. An example is the 'kiwi' recipe format, which builds products and isos, but uses rpm packages to setup the build process.
>
> OBS currently supports 'rpm', 'deb' (debian), 'arch' as package formats and 'spec', 'dsc', 'kiwi' (both product and appliances), 'arch', 'preinstallimage' and 'simpleimage' as recipe formats.

What would be nice is to see:

> OBS currently supports 'rpm', 'deb' (debian), 'arch', __'AppImage'__ as package formats and 'spec', 'dsc', __'bash script' or '.yml file'__, 'kiwi' (both product and appliances), 'arch', 'preinstallimage' and 'simpleimage' as recipe formats.

## Open questions
* How to make an AppImage when a SPEC file already exists, e.g., https://build.opensuse.org/package/show/home:antonbatenev:tox/qtox-alpha --> (Answer still to be verified - perhaps there is a better way) Clone the existing repository and add a `appimage.yml`
* How to build https://build.opensuse.org/package/show/home:probono/Qtractor (nothing provides libserd-devel, nothing provides libsord-devel, nothing provides libsratom-devel, liblilv-devel, nothing provides libsuil-devel) -> If the needed packages are available in some user's repository on OBS, then __above__ `<path project="OBS:AppImage" repository="AppImage"/>` of your project's meta insert a similar tag with the repository in which the needed packages are available
* Who could set MIME types for `*.AppImage` to octet-stream or something like that on http://download.opensuse.org/repositories/home:/probono/AppImage/ so that the browser doesn't try to display it?
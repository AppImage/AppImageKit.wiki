# Using Open Build Service to generate AppImages

This page descibes how to use Open Build Service, particularly [openSUSE Build Service](https://build.opensuse.org/), to generate [AppImage](http://appimage.org/) bundles. An AppImage contains an application and everything it needs to run on various target systems (distributions) that cannot reasonably be expected to come in a recent enough version as part of the default installation of those target systems.

## Introduction

### Purpose of this page

This page is about using Open Build Service to generate AppImages. This is a work in progress. Please contribute to this page in order to eventually turn it into a Howto.

### Current state

In March 2017, [adrianS](https://github.com/adrianschroeter) from the Open Build Service project has started adding support for the AppImage format. At the time of this writing, this is still a work-in-progress, experimental thing, and not much documentation exists. So this page is mainly notes for AppImage developers at this point. adrianS mentioned that he will announce it when he deems it ready.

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
  <repository name="AppImage">
    <path project="OBS:AppImage" repository="AppImage"/>
    <arch>x86_64</arch>
  </repository>
</project>
```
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

Scripts can be executed in the form of a `Recipe` file or using the script
hooks of the `appimage.yml` file.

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
  - linuxdeployqt $BUILD_APPDIR/usr/share/applications/*.desktop -bundle-non-qt-libs -verbose=3
  - find $BUILD_APPDIR -executable -type f -exec ldd {} \; | grep ' => /usr' | cut -d ' ' -f 2-3 | sort | uniq
```

__Question:__ Doing this currently results in

```
We have no default Recipe file atm, try with post script from yml file
/usr/src/packages/QtQuickApp-0-x86_64 /usr/src/packages/SOURCES
+ cd '/usr/src/packages/SOURCES//QtQuickApp*'
/tmp/recipe_script: line 1: cd: /usr/src/packages/SOURCES//QtQuickApp*: No such file or directory
/usr/src/packages/SOURCES
/usr/src/packages/QtQuickApp-0-x86_64 /usr/src/packages/SOURCES
No .desktop file found, skipping AppImage creation
No live-build result found
```

We have to also upload a file called `_service` containing

```
<services>
<!-- current manual defined service -->
  <service name="obs_scm">
    <param name="url">https://github.com/probonopd/QtQuickApp.git</param>
    <param name="scm">git</param>
    <param name="filename">QtQuickApp.obscpio</param>
  </service>
<!-- the future
  <service name="appimage"/>
-->
</services>
```

Is this a bug?

__Note:__ The resulting AppImage is currently broken, saying

```
root@host:/home/me# /home/me/Downloads/QtQuickApp-0-x86_64.AppImage 
This application failed to start because it could not find or load the Qt platform plugin "xcb".

Reinstalling the application may fix this problem.
Aborted
```

This is a bug in linuxdeployqt and/or the Qt used by OBS: https://github.com/probonopd/linuxdeployqt/issues/99 - any help appreciated.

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

## Using a standard rpm package built to create also an AppImage

__NOTE: This is the former way how to build inside of OBS. It still works, but it is not the recommended way anymore.__ In order to use this hook, you need to create a package, and upload source code into it. To do this:

* Go to your home project
* Click on "Create package"
* Enter at least a name (don't need title and description but they can be helpful for others to find your package on OBS)
* Click "Save changes"
* On the resulting page, under "Source Files", click "Add file"
* Either upload a local file or select "remote URL" to enter a file on a server. For example, on [this GitHub Releases page](https://github.com/hvoigt/qt-hello-world/releases) there is a file `https://github.com/hvoigt/qt-hello-world/archive/upstream/0.0.1.tar.gz`. Enter that URL into the "Upload from" field
* Click "Save changes". __I get a yellow box saying `The file '' has been successfully saved.` and a red box saying `Files could not be expanded: service error: service in progress` Is this an OBS bug?__
* It seems that these are just cosmetic issues. Click on "Overview". After some time your should see two entries under "Source Files": `_service` (this tells OBS where to download the source tarball from) and `_service:download_url:0.0.1.tar.gz` (the source tarball that OBS has downloaded for you from there).

At this point you will see, on the right-hand side of the page, `AppImage | x86_64 | broken`. It has the status "broken" because we didn't tell OBS yet how to compile that source package. This will be covered in the next section.

### Writing a spec file

In order for OBS to compile the source code contained in the tarball, we need to tell it how to compile it. Essentially you have to do what you would have to to to create an rpm file, namely, write a spec file. This is great for projects that want to generate rpms anyway but __(personal opinion) overly complicated if you just want to build AppImages and never have had exposure to spec files before__.

A spec file is conceptually similar to a `.travis.yml` file that you might know from building on `Travis CI`. Compared to a `.travis.yml` file, however, it does not handle any aspects related to the build environment itself (e.g., which distribution to build on), as these are handled by OBS outside of the spec file. Also, the spec file appears to be much more rigid in the sense that you can't just put in arbitrary bash commands as you would with a `.travis.yml` file.

So, to write a minimal spec file to build the Qt "hello world" source code we configured above, do the following:

* Click on "Add file"
* Enter Filename `helloworld.spec`
* Click "Save changes". __I get a yellow box saying `The file 'helloworld.spec' has been successfully saved.` and a red box saying `Files could not be expanded: service error: service in progress` Is this an OBS bug?__
* It seems that these are just cosmetic issues. Click on "Overview". 
* Click on "helloworld.spec`
* In the box next to "1" (this is acually a text editor in disguise, why is the box only one line?) enter

```
Summary:        Unused Description
Name:           qt-hello-world
Version:        0.0.1
Release:        1
License:        GPL+
Group:          Development/Tools
Source0:        %{version}.tar.gz
BuildRequires:  pkgconfig(Qt5Core)
BuildRequires:  libQt5Widgets-devel

BuildRoot: %{_tmppath}/%{name}-%{version}-%{release}-buildroot

%define qmake qmake-qt5

%description
Qt Hello World

%prep
# http://pkgbuild.sourceforge.net/spec-files.txt
# Can I get rid of the hardcoded path, and use whatever the tarball contains?
%setup -q -n %{name}-upstream-%{version}

%build
%qmake
%{__make}

%install
# %make_install INSTALL_ROOT=%{buildroot}
# FIXME: "make: Nothing to be done for 'install'."
# So it seems I need to find where the binaries are and copy them in place by hand.
mkdir -p $RPM_BUILD_ROOT/%{_bindir}
find -executable -iname '*%{name}*' -exec mv {} $RPM_BUILD_ROOT/%{_bindir}/ \;
find -executable -iname '*.desktop' -exec mv {} $RPM_BUILD_ROOT/ \;

# AppImage generation fails if there is no desktop file
mkdir -p $RPM_BUILD_ROOT/%{_datadir}/applications/
cat > $RPM_BUILD_ROOT/%{_datadir}/applications/%{name}.desktop <<EOF
[Desktop Entry]
Name=QtHelloWorld
Exec=qt-hello-world
Type=Application
Categories=Development;
Icon=qt-hello-world
EOF

# Just a dummy for now. Should place a real icon here
mkdir -p $RPM_BUILD_ROOT/%{_datadir}/pixmaps/
touch $RPM_BUILD_ROOT/%{_datadir}/pixmaps/%{name}.png

%files
%defattr(-,root,root)
# QUESTION: Can't the files be determined automatically?
# I want everything in $RPM_BUILD_ROOT.
# E.g., somehting like "find $RPM_BUILD_ROOT"
# How do I figure out what to put here?
%{_bindir}/%{name}
%{_datadir}/applications/%{name}.desktop
%{_datadir}/pixmaps/%{name}.png
```

__NOTE: The above is NOT working yet. A rpm but no AppImage gets built.__

This is because of `ERROR: No sufficient Category definition`.

## Inspecting the results

## Ideas for next steps

* AppImage support should be made a first-class citizen build target on OBS
* Spec file writing should be automated/removed
* The generated AppImages could be tested automatically to run on various target systems (e.g., the oldest still-supported LTS versions of the major distributions)
* For AppImages released on OBS by the original application author or group (i.e., "upstream builds"), metadata about successfully built AppImages should be pushed to openDesktop.org, so that they would appear on sites like https://www.linux-appimages.org and https://www.linux-apps.com automatically

>  OBS differentiates between the format of the build recipes and the format of the installed packages. For example, the 'spec' recipe format is used to build 'rpm' packages by calling rpmbuild. In most cases the build result format is the same as the package format used for setting up the build environment, but sometimes the format is different. An example is the 'kiwi' recipe format, which builds products and isos, but uses rpm packages to setup the build process.
>
> OBS currently supports 'rpm', 'deb' (debian), 'arch' as package formats and 'spec', 'dsc', 'kiwi' (both product and appliances), 'arch', 'preinstallimage' and 'simpleimage' as recipe formats.

What would be nice is to see:

> OBS currently supports 'rpm', 'deb' (debian), 'arch', __'AppImage'__ as package formats and 'spec', 'dsc', __'bash script' or '.yml file'__, 'kiwi' (both product and appliances), 'arch', 'preinstallimage' and 'simpleimage' as recipe formats.

## Open questions
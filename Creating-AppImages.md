## Building AppImageKit

Use an old system for building (at least 2-3 years old) to ensure the binaries run on older systems too. (Or use LibcWrapGenerator to ensure the build products run on older glibc versions; but to get started it might be the easiest to use a not too recent build system.)

```
sudo apt-get update ; sudo apt-get -y install libfuse-dev libglib2.0-dev cmake git libc6-dev binutils realpath fuse squashfs-tools # debian, Ubuntu
yum install git cmake binutils fuse glibc-devel glib2-devel fuse-devel gcc zlib-devel libpng12 squashfs-tools # Fedora, RHEL, CentOS
git clone https://github.com/probonopd/AppImageKit.git
cd AppImageKit
cmake .
make
```

Once you have built AppImageKit, try making an AppImage, e.g., of Leafpad. The following has been tested on Ubuntu:

```
export APP=leafpad && ./apt-appdir/apt-appdir $APP && ./AppImageAssistant.AppDir/package $APP.AppDir $APP.AppImage && ./$APP.AppImage
```

(This is just a proof-of-concept, in reality you should use a proper "recipe" script or AppDirAssistant to create proper AppDirs in order to ensure binary compatibility of your AppImages. See the [Wiki](https://github.com/probonopd/AppImageKit/wiki) for details and for examples on how to bundle real-world software such as LibreOffice, Google Chrome, and others as AppImages.)

## Creating AppImages

The general workflow for creating an AppImage involves the following steps:
 1. __Gather suitable binaries__. If the application has already been compiled, you can use existing binaries (for example, contained in .tar.gz, deb, or rpm archives). Note that the binaries must not be compiled on newer distributions than the ones you are targeting. In other words, if you are targeting Ubuntu 9.10, you should not use binaries compiled on Ubuntu 10.04. For upstream projects, it might be advantageous to compile special builds for use in AppImages, although this is not required.
 2. __Gather suitable binaries of all dependencies__ that are not part of the base operating systems you are targeting. For example, if you are targeting Ubuntu, Fedora, and openSUSE, then you need to gather all libraries and other dependencies that your app requires to run that are not part of Ubuntu, Fedora, and openSUSE.
 3. __Create a working AppDir__ from your binaries. A working AppImage runs your app when you execute its AppRun file.
 4. __Turn your AppDir into an AppImage__. This compresses the contents of your AppDir into a single, self-mounting and self-executable file.
 5. __Test your AppImage__ on all base operating systems you are targeting. This is an important step which you should not skip. Subtle differences in distributions make this a must. While it is possible in most cases to create AppImages that run on various distributions, this does not come automatically, but requires careful hand-tuning.

While it would theoretically be possible to do all these steps by hand, AppImageKit contains tools that greatly simplify the tasks.

### Using apt-appdir

Most of the time, the software you would like to package as an AppImage has already been packaged for one of the commonly used distributions. At the time of this writing, most software was available for Ubuntu (including software in personal package archives, PPAs) and other repositories. If your app is already available there (and chances are), then it is especially straightforward to create an AppImage using the tools contained in the AppImageKit.

Run the version of Ubuntu that you are targeting, or an older version. Do not run a newer version of Ubuntu than the one you are targeting, or your AppImage will likely not run on the targeted version. It is recommended to run from the official Ubuntu Live CD (or Live USB) system, since this is guaranteed to be in a known default state.

If your software is available in a PPA or other third-party repository, add the repository to the system (by editing `/etc/apt/sources.list` or by using add-apt-repository).

Run `sudo apt-get update` to refresh the package information.

Run `apt-appdir`. For example, if you would like to create an AppImage of gnubik, run 

```
export APP=gnubik && ./apt-appdir/apt-appdir $APP && ./AppImageAssistant.AppDir/package $APP.AppDir $APP.AppImage && ./$APP.AppImage
```

This is similar to running apt-get install gnubik; however, instead of installing the app to your system it creates an AppImage of your app. Note that the AppImage contains gnubik.desktop and AppRun.

__Note:__ This section is outdated, `apt-appdir` is deprecated and has been replaced by `.yml` files.

__Note:__ `apt-appdir` automatically fetches dependencies that are not part of your current operating system installation. This is possibly not enough to satisfy all dependencies that are not part of all the distributions that you are targeting. Hence, you might have to copy some additional dependencies into your AppDir manually, until it runs on all the distributions that you are targeting.

__Note:__ `apt-appdir` automatically patches the binaries in your AppImage so that the absolute path `/usr` is replaced with the relative path `././` (which simply means "here"), effectively making the binaries relocateable. While this is sufficient for most C/C++ apps, it might not be sufficient for apps using some higher-level frameworks such as Perl, Python, C#, etc. In this case, you have to adjust your app manually until it runs from any location ("relocateable").

Double-click AppRun. The `gnubik` app should run. The `gnubik.desktop` file tells `AppRun` which executable should be executed. You could also try coping your `AppDir` to the other systems targeted, like Fedora and openSUSE, and check whether your app runs there as well. However, this step will be done (with great simplification) later on.

__Note:__ If your app does not run when you double-click the `AppRun` file, then you need to fix this first before you can progress to making an AppImage out of the AppDir. The strace command can be helpful in determining files that cannot be found by the app (e.g., `strace -eopen -f ./AppRun 2>&1 | grep ENOENT` gives you all the files that are tried to be opened but not found).

### Using AppImageAssistant to convert an AppDir into an AppImage

__Note:__ This section is outdated, `AppImageAssistant` is deprecated and will be replaced by `appimagetool.`

Run __AppImageAssistant__ and select the `gnubik.AppDir/` that you just created. AppImageAssistant will guide you through the process of creating the AppImage. In the process, it checks whether your `gnubik.desktop` file has all the necessary information, whether the icon is available, and whether the executable specified in the `gnubik.desktop` file can be found in the `gnubik.AppDir/usr/bin` directory.

__Note:__ If the icon is not found, make sure that you have a 48x48 pixel png file called `gnubik.png` either in `gnubik.AppDir/` or in the appropriate `gnubik.AppDir/usr/share/icons/...` subdirectory (as per the Desktop File Specification).

At the end of the AppImageAssistant, you will be prompted to run your AppImage in various test environments, such as the targeted versions of Ubuntu, Fedora, and openSUSE. AppImageAssistant runs your AppImage in a special chroot environment based on each distribution's Live CD image.

Be sure not to release an AppImage that you have not tested on each of the distributions you are targeting. While it is reasonably safe to assume that later versions of the distributions you have tested will still run your AppImage (at least if they are carefully designed), it is not safe to assume that other distributions will do so, too.

__Note:__ For this to work, you need to prepare squashfs images of the targeted base operating systems. Instructions on how to do this can be found at http://portablelinuxapps.org/forum.

Optionally, if you would like to distribute your AppImage to your users, rename it to "AppName Version", e.g., "GNUbik 1.0" and put it up for download. Please do _not_ put the AppImage inside a compressed archive, since it is already compressed by itself.

Optionally, add a download link to your AppImage to the https://github.com/probonopd/AppImageKit/wiki/AppImages page.

### Manually creating an AppDir

If your software has not yet been packaged for Ubuntu (or if you simply like doing things "from scratch"), then you can create your AppDir manually. In that case, replace steps 1-4 above with:

Create an AppDir structure that looks (as a minimum) like this:

```
MyApp.AppDir/
MyApp.AppDir/AppRun
MyApp.AppDir/myapp.desktop
MyApp.AppDir/myapp.png
MyApp.AppDir/usr/bin/myapp
MyApp.AppDir/usr/lib/libfoo.so.0
```

Of course you can leave out the library if your app does not need one, or if all libraries your app needs are already contained in every base operating system you are targeting.

Your binary, myapp, must not contain any hardcoded paths that would prevent it from being relocateable. You can check this by running `strings MyApp.AppDir/usr/bin/myapp | grep /usr`. Should this return something, then you need to modify your app programmatically (e.g., by using relative path or by using [binreloc](https://github.com/ximion/binreloc)). If you prefer not to change the source code of your app and/or would not like to recompile your app, you can also patch the binary, for example using the command `sed -i -e 's|/usr|././|g' MyApp.AppDir/usr/bin/myapp`.

Also see https://www.gnu.org/software/gnulib/manual/html_node/Supporting-Relocation.html It has been a pain for many users of GNU packages for a long time that packages are not relocatable. The relocatable-prog module aims to ease the process of making a GNU program relocatable.

__Note:__ The same is true for any helper binaries and/or libraries that your app depends on. You can do so with `cd MyApp.AppDir/usr/ ; find . -type f -exec sed -i -e 's|/usr|././|g' {} \; ; cd -` which replaces all occurences of `/usr` with `././`, which simply means "here".

myapp.desktop should contain (as a minimum):

```
[Desktop Entry]
Name=MyApp
Exec=myapp
Icon=myapp
```

Then, proceed with step 5 from above.

## Creating portable AppImages

For an AppImage to run on most systems, the following conditions need to be met:
 1. The AppImage needs to include all libraries and other dependencies that are not part of all of the base systems that the AppImage is intended to run on
 2. The binaries contained in the AppImage need to be compiled on a system not newer than the oldest base system that the AppImage is intended to run on
 3. The AppImage should actually be tested on the base systems that it is intended to run on

### Binaries compiled on old enough base system

The ingredients used in your AppImage should not be built on a more recent base system than the oldest base system your AppImage is intended to run on. Some core libaries, such as glibc, tend to break compatibility with older base systems quite frequently, which means that binaries will run on newer, but not on older base systems than the one the binaries were compiled on.

If you run into errors like this

```
failed to initialize: /lib/tls/i686/cmov/libc.so.6: version `GLIBC_2.11' not found
```

then the binary is compiled on a newer system than the one you are trying to run it on. You should use a binary that has been compiled on an older system. Unfortunately, the complication is that distributions usually compile the latest versions of applications only on the latest systems, which means that you will have a hard time finding binaries of bleeding-edge softwares that run on older systems. A way around this is to compile dependencies yourself on a not too recent base system, and/or to use [LibcWrapGenerator](https://github.com/probonopd/AppImageKit/tree/master/LibcWrapGenerator).

When producing AppImages for the Subsurface project, I have had very good results by using __CentOS 6__. This distribution is not too recent (current major CentOS version minus 1) while there are still the most recent Qt and modern compilers for it in the [EPEL](https://fedoraproject.org/wiki/EPEL) and [devtools-2](http://people.centos.org/tru/devtools-2/) (the community equvalent of the Red Hat Developer Toolset 2) repositories. When using it for compilation, I found the resulting binaries to run on a wide variety of systems, including __debian oldstable__ (wheezy).

Be sure to check https://github.com/probonopd/AppImages, this is how I build and host my AppImages and the build systems to produce them in the cloud using travis-ci, docker, docker-hub, and bintray. Especially check the recipes for Subsurface and Scribus.

See https://github.com/probonopd/AppImageKit/wiki/Docker-Hub-Travis-CI-Workflow for a description on how to set up a workflow involving your GitHub repository, Docker Hub, and Travis CI for a fully automated continuous build workflow.

You could also consider to link some exotic libraries statically.
Yes, even debian does that:
https://lintian.debian.org/tags/embedded-library.html

### Testing

To ensure that the AppImage runs on the intended base systems, it should be thoroughly tested on each of them. The following testing procedure is both efficient and effective: Get the previous version of Ubuntu, Fedora, and openSUSE Live CDs and test your AppImage there. Using the three largest distributions increases the chances that your AppImage will run on other distributions as well. Using the previous (current minus one) version ensures that your end users who might not have upgraded to the latest version yet can still run your AppImage. Using Live CDs has the advantage that unlike installed systems, you always have a system that is in a factory-fresh condition that can be easily reproduced. Most developers just test their software on their main working systems, which tend to be heavily customized through the installation of additional packages. By testing on Live CDs, you can be sure that end users will get the best experience possible.

I use ISOs of Live CDs, loop-mount them, chroot into them, and run the AppImage there. This way, I need approximately 700 MB per supported base system (distribution) and can easily upgrade to newer versions by just exchanging one ISO file. The following script automates this for Ubuntu-like (Casper-based) and Fedora-like (Dract-based) Live ISOs:

```
sudo ./AppImageAssistant.AppDir/testappimage /path/to/elementary-0.2-20110926.iso ./AppImageAssistant.AppImage
```

## Environment variables

By default, AppRun sets some variables such as `LD_LIBRARY_PATH` before executing the payload application. While this is sufficient in most cases, it may lead to issues if the payload application launches other applications that reside in the base system, that is, outside of the AppImage. KDevelop is an example of such an application. In these cases, the [appimage-exec-wrapper](https://quickgit.kde.org/?p=scratch%2Fbrauch%2Fappimage-exec-wrapper.git&a=tree) library can be used together with the AppImage distribution mechanism. Place the library somewhere in your AppImage and point `LD_PRELOAD` to it before launching your application. Whenever your application invokes a child process through `execv()` or `execve()`, this wrapper will intercept the call and see if the child process lies outside of the bundled appdir. If it does, the wrapper will attempt to undo any changes done to environment variables before launching the process, since you probably did not intend to launch it with e.g. the `LD_LIBRARY_PATH` you previously set for your application.
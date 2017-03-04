# Using Open Build Service

This page descibes how to use Open Build Service to generate AppImages.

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
* You can build AppImages in "automatic, consistent and reproducible way". This means that unlike when you build your AppImages on, e.g., Travis CI, where you can pull in arbitrarily changing build dependencies and AppImage ingredients from the net, your builds on Open Build Service can only use build dependencies and AppImage ingredients that have their source code in distribution repositories or on Open Build Service. While this may be a limitation in some cases (e.g., for agile/continuous builds), it means that the build result is much more reproducible.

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
    <path project="science" repository="openSUSE_Leap_42.1"/>
    <path project="CrossToolchain:avr" repository="openSUSE_Leap_42.1"/>
    <path project="OBS:AppImage" repository="AppImage"/>
    <arch>x86_64</arch>
  </repository>
</project>
```
Be sure to replace `YOURUSERNAME` with your actual user name on OBS.

## Creating a package and uploading source code

In order for OBS to build source code, you need to create a package, and upload source code into it. To do this:

* Go to your home project
* Click on "Create package"
* Enter at least a name (don't need title and description but they can be helpful for others to find your package on OBS)
* Click "Save changes"
* On the resulting page, under "Source Files", click "Add file"
* Either upload a local file or select "remote URL" to enter a file on a server. For example, on [this GitHub Releases page](https://github.com/hvoigt/qt-hello-world/releases) there is a file `https://github.com/hvoigt/qt-hello-world/archive/upstream/0.0.1.tar.gz`. Enter that URL into the "Upload from" field
* Click "Save changes". __I get a yellow box saying `The file '' has been successfully saved.` and a red box saying `Files could not be expanded: service error: service in progress` Is this an OBS bug?__
* It seems that these are just cosmetic issues. Click on "Overview". After some time your should see two entries under "Source Files": `_service` (this tells OBS where to download the source tarball from) and `_service:download_url:0.0.1.tar.gz` (the source tarball that OBS has downloaded for you from there).

## Writing a spec file

## Inspecting the results

## Next steps

## Open questions
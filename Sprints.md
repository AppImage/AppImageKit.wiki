## User Stories
1. "I as a user want to download an AppImage from the OCS Desktop app, the openDesktop.org stores an/or the original author's download page, and run it through AppImageUpdate in order to update to the latest version"
1. "I as a user want to update an AppImage using the OCS Desktop app, regardless of where I had downloaded it from originally, and even if I copied it over network, USB, etc., in order not to have to manually manage repositories, etc."
1. "I as an application author want to make my AppImage self-updateable from the menu, "Check for newer version and update..."
1. "I as an application author who puts OCS-provided AppImages into openDesktop.org stores don't want to need to do anything special to have automatic updates work"
1. "I as a zsync user want to be able to use the new infrastructure with existing zsync files and the old zsync with the new zync files to maximize compatibility"

# Sprint 1: AppImageUpdate (02.10.-20.10.2017)

## Architecture and estimation

* __mock libappimageupdate__: To find out how to consume this from OCS-Store  
    :white_check_mark:
* __libzsync2__: Convert the functionality of zsync-curl into libzsync (using libcurl), keeping librcksum and libzsync code, but rewriting frontend code), including new zsync2 CLI tool (demo app, drop-in replacement for zsync/zsync-curl) and Unit tests -- 7 days  
    :white_check_mark:
* __libappimageupdate__: Convert the functionality of the appimageupdate bash script into a C/C++ library, and test it with unit/functionality tests -- 2 days  
    :white_check_mark:
* __appimageupdate__: Write a CLI frontend for libappimageupdate providing the same functionality as the current tool - 1 days   
    :white_check_mark:
* (Qt based? - ideally small at runtime. Statically comiled Qt? FLTK if it looks native? Vala/GTK+ 2?) __AppImageUpdate__: Write a GUI tool using libappimageupdate that can serve as a drop-in replacement for the old AppImageUpdate GUI tool -- 1 days   
    :white_check_mark:

If time left:

* Spend 2 hours trying to understand how bittorrent works and how much it really differs from the above, and whether the two could be merged (timeboxed to 2 hours) 
* Think about how AppImageUpdate could be embedded into AppImages, and how it could be detected by companion tools (such as the standalone AppImageUpdate or OCS-Store)   
    :white_check_mark:

Total: about 12 working days

# Sprint 2: AppImageUpdate (23.10.-10.11.2017)

* __libappimageupdate__: Finish the library and document its use for Akira to integrate into OCS-Store desktop app: 5 days   
    :white_check_mark:
* __appimageupdate__: Fix the remaining issues so that a) AppImageUpdate can update itself b) errors are properly handled with clear error messages 2 days   
    :white_check_mark:
* Make it easy to embed AppImageUpdate could be embedded into AppImages for a self-updating experience similar to Sparkle Framework for macOS: 1 day
* Work with Akira to integrate into OCS-Store desktop app 2-3 days
* Improve standalone tools' UX and feature completeness (zsync2 CLI and AppImageUpdate CLI/GUI) 2 days   
    :white_check_mark:

Total: 10 working days

# Sprint 3: zsync2, zsyncmake2 (11.11.-29.11.2017)

* Implement remaining feature requests (consult GitHub issues of AppImageUpdate/zsync2) (5d) :white_check_mark:
* Work with Akira on integrating AppImage update feature into OCS-Desktop app similar to the screenshots provided (2d)
* Implement __zsyncmake2__ (2-3d) :white_check_mark:
  * Last big feature missing for __zsync2__
  * Introducing "custom headers" (should (but don't have to) be prefixed with `X-`) which can be used to store auxiliary information, e.g. by sites like openDesktop.org, or [AppImageUpdate for more efficient updates](https://github.com/AppImage/AppImageKit/issues/525)
  * Ability to create a proper C++ API for use by third party applications (AppImageKit itself will probably make use of this)
* Finish self update concept :white_check_mark:
  * Incorporate feedback from potential users
  * Document in the AppImage wiki (0.5d - 1d)
  * Add self updating to existing libappimageupdate guide (0.5d)
* Remaining time:
  * Improve CMake configuration (fix issues, improve inter-operability) :white_check_mark:
  * Move AppImageUpdate information to [AppImage Wiki](https://github.com/AppImage/AppImageKit/wiki/) (reason: easier to find information on all things AppImage if it is not scattered around)

# Sprint 4: AppImageKit (30.11.-16.12.2017) (draft; not exhaustive)
* Rework build system :white_check_mark:
  * Finally make full switch to CMake
  * Fix dependency issues :white_check_mark:
  * Integrate libappimage into the rest of the build system
  * Restructure repository layout
* Continue to work with Akira on integrating AppImage update feature into OCS-Desktop app similar to the screenshots provided :white_check_mark:
* Work with Alexis on writing and improving a libappimage for use within AppImageKit and third party projects
  * Expose common functionality like desktop integration
  * Improve code quality, improve portability (e.g., by removing the dependency on glib)
  * Potential users: Linux distributions, potentially also other users like OCS-Desktop or OCS websites
* (azubieta) `appimaged` overhaul :white_check_mark:
  * Fix memory leaks
  * Make more efficient
  * Determine whether rewrite is needed
* XDG thumbnailer spec conforming AppImage type-2 thumbnailer (note: should have no dependencies in addition to those in `AppImage.c` if possible so that we can re-use the code there) :white_check_mark: (remark: XDG thumbnailing doesn't work on KDE based desktops, due to lack of support for the standard, working on a custom thumbnailer)

![icons](https://user-images.githubusercontent.com/2480569/33220924-fef74b7e-d143-11e7-9cff-57fefe713bdc.png)


# 18.12.17 - 26.01.2018 -- no sprint planned

* Try to merge current pull requests in AppImageKit
* Review existing code
* Housekeeping
  * Prioritize existing issues
  * Close outdated and/or resolved issues
* Meditate about existing feature requests, and make plans about implementation
* Finish OCS-Store AppImage updating implementation
  * Think about desktop integration
  * Make use of code contributed by @azubieta regarding libappimage and desktop integration

# Sprint 5: AppImage support in third party tools (05.02. - 16.02.)
 * Test AppImage update feature integrated by Akira into OCS-Desktop app and give feedback
 * Consider writing plugin for GNOME Software to display AppImage data from OCS (and/or  https://appimage.github.io/feed.json) - see https://github.com/AppImage/AppImageKit/issues/244 and https://github.com/AppImage/AppImageKit/issues/58#issuecomment-275901950
 * "Plasma Discover will have Flatpak and Snap in 5.12" - bring in AppImage using data from OCS (and/or  https://appimage.github.io/feed.json)
 * Implement reproducible builds -- https://github.com/AppImage/AppImageKit/issues/625
 * Evaluate AppImageUpdate UI implementation in Qt/Gtk+
   * should be designed to be reusable, so that other applications can just link to libappimageupdate and the related UI class and display a standard UI which automatically updates the according AppImage


# Concepts

### GUI integration

Applications making use of libappimageupdate should implement one of two cases

__Case 1: An application that "updates itself" (example: Krita).__ Role model is Sparkle Framework on the Mac. Implement a "Check for updates..." menu item that, when selected by the user, checks for updates and has a GUI similar to this:

![sparkle1](https://user-images.githubusercontent.com/2480569/31623386-8c950a70-b29f-11e7-894f-a257b5cc8bd9.png)
![sparkle2](https://user-images.githubusercontent.com/2480569/31623387-8cb381e4-b29f-11e7-98c7-e199235950e6.png)
![sparkle3](https://user-images.githubusercontent.com/2480569/31623388-8cfa5b32-b29f-11e7-9e91-d1ddcb1e2fdf.png)

__Case 1: An application that "updates other AppImages" (example: OCS-Store app).__ Role model is Mac App Store on the Mac. Make the application find AppImages that exist on the user's system in certain directories (listed [here](https://github.com/AppImage/AppImageKit/blob/appimagetool/master/README.md#appimaged-usage)), and offer a GUI similar to this:

![mas1](https://user-images.githubusercontent.com/2480569/31623458-c9320bea-b29f-11e7-88e1-213e3a16635f.jpg)
![mas2](https://user-images.githubusercontent.com/2480569/31623460-c9574234-b29f-11e7-993e-dd9feee63900.jpg)

Only in the case of errors, give additional information to the user and tell what happened in an error dialog box:

![error](https://user-images.githubusercontent.com/2480569/31623482-ddcedaba-b29f-11e7-9089-9488b107ef78.png)

As a bonus, place an icon into the dock and a progress bar into the icon like this:

![dld](https://user-images.githubusercontent.com/2480569/31623517-f8a1ab88-b29f-11e7-9501-34eee939103c.jpg)

There is APIs for that on the Linux desktop: See https://github.com/AppImage/AppImageKit/issues/256
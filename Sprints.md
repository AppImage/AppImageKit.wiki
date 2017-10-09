# Sprint 1: AppImageUpdate (01.10.-18.10.2017)

## User Stories
1. "I as a user want to download an AppImage from the OCS Desktop app, the openDesktop.org stores an/or the original author's download page, and run it through AppImageUpdate in order to update to the latest version"
1. "I as a user want to update an AppImage using the OCS Desktop app, regardless of where I had downloaded it from originally, and even if I copied it over network, USB, etc., in order not to have to manually manage repositories, etc."
1. "I as an application author want to make my AppImage self-updateable from the menu, "Check for newer version and update..."
1. "I as an application author who puts OCS-provided AppImages into openDesktop.org stores don't want to need to do anything special to have automatic updates work"
1. "I as a zsync user want to be able to use the new infrastructure with existing zsync files and the old zsync with the new zync files to maximize compatibility"

## Architecture and estimation

* __mock libappimageupdate__: To find out how to consume this from Electron ✔
* __libzsync2__: Convert the functionality of zsync-curl into libzsync (using libcurl), keeping librcksum and libzsync code, but rewriting frontend code), including new zsync2 CLI tool (demo app, drop-in replacement for zsync/zsync-curl) 4 days
* __libappimageupdate__: Convert the functionality of the appimageupdate bash script into a C/C++ library - 1 days
* __appimageupdate__: Write a CLI frontend for libappimageupdate providing the same functionality as the current tool - 0.5 days
* (Qt based? - ideally small at runtime. Statically comiled Qt? FLTK if it looks native? Vala/GTK+ 2?) __AppImageUpdate__: Write a GUI tool using libappimageupdate that can serve as a drop-in replacement for the old AppImageUpdate GUI tool  - 1 days
* __Unit tests__: 1-2 days
* __Electron AppImageUpdate demo code__ on how to call libappimageupdate from within an Electron-based app to a) update "itself" b) update another AppImage. We need to find out how to do this asap, ideally using a mock libappimageupdate

If time left:

* Spend 2 hours trying to understand how bittorrent works and how much it really differs from the above, and whether the two could be merged (timeboxed to 2 hours) 
* Think about how AppImageUpdate could be embedded into AppImages, and how it could be detected by companion tools (such as the standalone AppImageUpdate or OCS-Store)

Total: about 10 working days

## Impediments

1. Clarify how to call a library from Electron <- suggested a daemon solution, wants D-Bus then, not sure how it's gonna work (otherwise, I guess he'll just call a binary)
1. C++11 - can it use the libstdc++ that comes with CentOS 6.8? - Otherwise we would have to bundle our own and decide at runtime whether it is newer or older than the one in the system, and act accordingly <- https://edwards.sdsu.edu/research/c11-on-centos-6/
Pitivi is a Free video editor with a beautiful and intuitive user interface, a clean codebase and a fantastic community. As part of its 2014 fundraiser effort, Pitivi provides universal bundles. Just download the one you need, extract the executable file, and double-click on it.

http://pitivi.ecchi.ca/bundles/

If you haven't realized by now, the "universal bundle" is actually an AppImage!
Thanks to the Pitivi team for being the first substantial upstream app to provide daily snapshot AppImages directly from the upstream project, which means we can get our software directly from the upstream rather than having to wait for a distribution to package it. Awesome!

The Pitivi team is using a Jenkins build server to build the software and create the AppImages every day https://ci.gstreamer.net/job/pitivi-bundling/

About the only thing that could be improved: Please don't put the (already compressed) AppImage into a .tar.xz which means that it has to be unpacked prior to being used. (It is just about avoiding users to need to `chmod +x` the `iso` file - but is that minor convenience really worth having to unpack a relative large download before being able to run it? Needing to use the command line to launch is quite a big inconvenient for basic end users to me)
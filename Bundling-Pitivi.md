Pitivi is a Free video editor with a beautiful and intuitive user interface, a clean codebase and a fantastic community. As part of its 2014 fundraiser effort, Pitivi provides universal bundles. Just download the one you need, extract the executable file, and double-click on it.

http://pitivi.ecchi.ca/bundles/

If you haven't realized by now, the "universal bundle" is actually an AppImage!
Thanks to the Pitivi team for being the first substantial upstream app to provide daily snapshot AppImages directly from the upstream project, which means we can get our software directly from the upstream rather than having to wait for a distribution to package it. Awesome!

The Pitivi team is using a Jenkins build server to build the software and create the AppImages every day https://ci.gstreamer.net/job/pitivi-bundling/

The already compressed AppImage file is packed into a .tar.xz so that users don't have to use the command line to `chmod +x` the .iso file. They prefer this even though it means users have to unpack a relative large download before being able to run.
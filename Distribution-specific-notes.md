To make "Desktop Linux" a viable platform to develop against, we either need to find the "least common denominator" by experimentation (as we have done for over a decade now), or get the main Linux distributions (Ubuntu, Fedora, openSUSE, Debian, etc.) to agree on a certain set of infrastructure that can be expected to be "there", in a consistant way, without unnecessary differences. This page is here to collect ideas on what would be worthwhile to standardize on.

## Kernel

In the over a decade experience with application bundles the kernel has proven never to be an issue, since the interface between the kernel and userland is stable, and Linus Torvalds is heavily defending a stable userland interface. So no action required as far as AppImage is concerned. Applications should ensure they can run on a vanilla kernel without extra patches.

## Paths

### Library filenames

The names of libraries should reflect the version as given by upstream. Currently it is not, resulting in the necessity for each application using it to bundle a private version, since the application cannot rely on the system-provided one. 

Example:
* Ubuntu 12.04 has `libarchive.so.12` desipte it being version 3.x
* Ubuntu 14.04 has `libarchive.so.13` desipte it being version 3.x

This should be changed so that every distribution that carries any version of libarchive version 3.x would contain `libarchive.so.3.xxx` and a symlink to `libarchive.so.3`, so that applications could rely on being able to link against `libarchive.so.3`.
 
The libarchive upstream developers say they can do nothing about this since the library filename is decided by distributions.

> We might be able to make the number more consistent across platforms, but it would require someone to do the research into how cmake and autoconf generate build numbers on the many different platforms.

References:
https://github.com/libarchive/libarchive/issues/817

### Library paths

Despite there being the FHS, filesystem paths are different on different reason for no apparent reason. They should be standardized between all distributions.

Example:
* Debian, Ubuntu: `/lib/i386-linux-gnu/`, `/lib/x86_64-linux-gnu/`
* openSUSE: `/lib/`, `/lib64/`

References:
* https://wiki.debian.org/Multiarch

## Basic libraries

Applications should be able to rely on certain basic infrastructure libraries to be provided by all distributions in the default installation. They should be standardized between all distributions.

### glibc

Ideally this library would be frozen indefinitely. Why is it necessary to still keep adding symbols to it, making software compiled against later versions fail on earlier versions? If freezing this is not realistic, then at least build systems should use older versions than what is available in the oldest still-supported available distributions, and the library should be only very infrequently and only if there are severe reasons that really require an update. Applications written against earlier versions of these should be guaranteed to still run with later versions of these.

* ld-linux.so.2
* ld-linux-x86-64.so.2
* libanl.so.1
* libBrokenLocale.so.1
* libcidn.so.1
* libcrypt.so.1
* libc.so.6
* libdl.so.2
* libm.so.6
* libmvec.so.1
* libnsl.so.1
* libnss_compat.so.2
* libnss_db.so.2
* libnss_dns.so.2
* libnss_files.so.2
* libnss_hesiod.so.2
* libnss_nisplus.so.2
* libnss_nis.so.2
* libpthread.so.0
* libresolv.so.2
* librt.so.1
* libthread_db.so.1
* libutil.so.1

These files are all part of the GNU C Library which should never be bundled. List was generated from a fresh build of glibc 2.25.

References:
https://www.gnu.org/software/libc/

### libstdc++.so.6

Ideally this library would be frozen indefinitely. Why is it necessary to still keep adding symbols to it, making software compiled against later versions fail on earlier versions? If freezing this is not realistic, then at least build systems should use older versions than what is available in the oldest still-supported available distributions, and the library should be only very infrequently and only if there are severe reasons that really require an update. Applications written against earlier versions of it should be guaranteed to still run with later versions of this.

* libstdc++.so.6

References:
https://gcc.gnu.org/wiki/Libstdc++

### OpenSSL

This should be abstracted in a way so that software compiled against OpenSSL would work against whatever version of OpenSSL comes with the system. Currently software compiled against a certain "letter" version (e.g., "f", "l") of OpenSSL will fail when another version of OpenSSL is available on the system. Applications written against earlier versions of it should be guaranteed to still run with later versions of this.

### OpenGL and Direct Rendering Manager (DRM)

OpenGL and the and Direct Rendering Manager (DRM) should be handled by the distribution and they should provide a clearly defined interface for applications to develop against. Build systems should use older versions than what is available in the oldest still-supported available distributions. Applications written against earlier versions of these should be guaranteed to still run with later versions of these.

* libGL.so.1
* libdrm.so.2

References:
* https://dri.freedesktop.org/wiki/DRM/

###

## Avoiding dependecies

Certain distribution functionality/libraries should be purely optional. Software compiled on distributions should never require these as hard dependencies, but should rather check whether these are available, and fall back gracefully if they are not there.

* `libselinux1`. Currently some software compiled on CentOS requires `libselinux1` even if SELinux is not used or wanted

## Distribution specific notes

* openSUSE lacks libpcre.so.3
* Fedora lacks libXp.so.6
* Fedora and openSUSE lack libtiff.so.4 (but can be symlinked cleverly)
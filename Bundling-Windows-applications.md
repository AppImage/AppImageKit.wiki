# Ongoing research

:warning: __CAUTION:__ The information on this page reflects ongoing research. Do not rely on it yet. We would appreciate your experimentation and contributions. Feel free to edit the page.

# Objectives

1. Create a version of WINE that runs from within an AppImage
2. In order to support running 32-bit Windows executables on 64-bit Linux systems, make it possible to bundle _any and all 32-bit dependencies, down to ld-linux.so.2_ inside the AppImage so that it needs no 32-bit libraries to be installed on the target system
3. Make it possible to use a read-only `$WINEPREFIX` that is stored inside the AppImage
4. Minimize the AppImage

# Plan of attack

## 1. Create a version of WINE that runs from within an AppImage

For 64-bit WINE on 64-bit Linux this is relatively straightforward. Here is an example, made by a third party, without our help: http://www.wildmediaserver.com/download.php (not developed by us) offers Linux versions which are basically Windows versions that bundle a minimal WINE subset.

But this approach will only be able to run 64-bit Windows executables, which are not always available, especially for legacy software that is often the reason for using WINE. Hence we will focus on 2.

## 2. Bundle any and all 32-bit dependencies

It appears that in order to run 32-bit Windows
applications, 32-bit Windows must be used, which in turn requires
32-bit `ld-linux.so.2` and `glibc`. But most 64-bit systems these days
don't have the 32-bit compatibility libraries installed anymore.

With other programs it is usually possible to manually load the 32-bit
ELF file with a private, bundled version of `ld-linux.so.2` like so:

```
wget -c http://security.ubuntu.com/ubuntu/pool/main/g/glibc/libc6-i386_2.24-9ubuntu2.2_amd64.deb
dpkg -x ./libc6*.deb .

HERE="$(dirname "$(readlink -f "${0}")")"

WINEPREFIX="$HERE/wineprefix/" \
"$HERE/lib32/ld-linux.so.2" --library-path "$HERE/lib32"
"$HERE/wine-stable/bin/wine" \
"$WINEPREFIX/drive_c/Program Files/App/App.exe" "$@"
```

__However, with WINE, this does not work.__ My guess is that WINE launches
other WINE instances through other mechanisms in the background, which
in turn don't get loaded using the specified
`"$HERE/lib32/ld-linux.so.2"` and `--library-path "$HERE/lib32"`.

WINE developer Alexandre Julliard [answered on wine-devel](https://www.winehq.org/pipermail/wine-devel/2017-November/119944.html):

> It's not possible in standard Wine, but you could probably hack
[`wine_exec_wine_binary()`](https://github.com/wine-mirror/wine/blob/a7ba4565878913b4497c5082b730c3ae34a9947c/libs/wine/config.c#L543-L607) in [`libs/wine/config.c`](https://github.com/wine-mirror/wine/blob/a7ba4565878913b4497c5082b730c3ae34a9947c/libs/wine/config.c) to add your special magic.

:construction: This needs to be done. We would highly welcome contributions.

In the meantime, we may get around this limitation by placing a symlink to our custom `ld-linux.so.2` at a fixed location such as `/tmp`, but it is an ugly hack.

## 3. Make it possible to use a read-only `$WINEPREFIX`

`$WINEPREFIX`, sometimes also called "WINE bottle", is the directory that contains the `drive_c` directory and configuration information for WINE. It is basically an isolated Windows environment that can hold one multiple applications together with the required dependencies, registry, etc. You can roughly think of it as a "simulated Windows hard disk".

Since Windows and Windows applications are not designed to run from read-only locations (such as AppImages), WINE checks for `$WINEPREFIX` to be writeable and owned by the currently running `$USER`. This makes it impossible to use the same `$WINEPREFIX` in multi-user setups. There are two possible solutions to this:

* Prior to running WINE, copy `$WINEPREFIX` to the user's `$HOME` and change the permissions so that the directory is owned by `$USER`. This is what most other implementations do. However, for large Windows applications, this means consuming a lot of space, and it is not in line with the AppImage philosophy which mandates that applications are kept compressed and read-only inside the AppImage all the time. _So we should not use this approach_
* Use an _overlay/union filesystem_ (similar to what is used on Linux Live ISOs) to make `$WINEPREFIX` appear writeable and owned by `$USER` by redirecting writes to a different (temporary) location. _We should use this approach_

## 4. Minimize the AppImage

Typically a WINE installation contains more files than a particular Windows executable requires during normal operation. Similarly, a typical Windows application installation contains more files than are needed for normal application execution (e.g., installers, uninstallers, updaters, temporary files etc). Hence, once we have a working `$WINEPREFIX`, we may want to reduce its footprint by removing everything that is not strictly needed for the execution of the application.

One way to achieve this is to monitor execution using tools like `strace`, and remove all files that are not opened.

# Step-by-step instructions

To be written
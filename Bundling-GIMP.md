```
# Fedora 23

# Enable repo that has the latest GIMP development binaries
sudo dnf -y copr enable ryanlerch/gimp-goat-invasion

# Build AppImageKit
sudo yum install -y git cmake binutils fuse glibc-devel glib2-devel fuse-devel gcc zlib-devel libpng12
git clone https://github.com/probonopd/AppImageKit.git
cd AppImageKit
cmake . && make
cd -

APP=gimp

# Turn into AppDir
./AppImageKit/apt-appdir/apt-appdir $APP

cd $APP.AppDir/

# Need to patch etc, otherwise it does not find its defaults; found with "grep -r /etc/gimp"
sed -i -e 's|/etc/gimp|./et/gimp|g' ./usr/bin/gimp-2.9
sed -i -e 's|/etc/gimp|./et/gimp|g' ./usr/lib64/libgimpbase-*
sudo mv etc/ usr/et

cat > ./AppRun <<\EOF
#!/bin/sh
cd "$(dirname "${0}")/usr"
GEGL_PATH=./lib32/gegl-0.3/:./lib64/gegl-0.3/ LD_LIBRARY_PATH="./lib:./lib32:./lib64:${LD_LIBRARY_PATH}" PATH="./bin/:./sbin/:./games/:../bin/:../sbin/:${PATH}" exec gimp-2.9 $@
EOF
chmod a+x ./AppRun

# Fix broken symlinks
BROKEN=$(find ./usr/lib* -xtype l)
for BROK in $BROKEN ; do
  LIB=$(echo $BROK | cut -d / -f 4)
  rm $BROK
  cp $(ldconfig -p | grep $LIB | cut -d ">" -f 2 | xargs) ./usr/lib/
done

cd -

# Now let's find out whether it runs on the latest Ubuntu too...
ISO=/isodevice/boot/iso/ubuntu-15.10-desktop-amd64.iso
sudo ./AppImageKit/AppImageAssistant.AppDir/testappimage $ISO ./$APP.AppDir

# No it does not. So we need to fix things. First, let's see which libraries are missing on Ubuntu.

sudo ./AppImageKit/AppImageAssistant.AppDir/testappimage $ISO ./$APP.AppDir/ 2>&1 | grep "not found" | sort | uniq
	libcrypto.so.10 => not found
	libicudata.so.54 => not found
	libicui18n.so.54 => not found
	libicuuc.so.54 => not found
	libjpeg.so.62 => not found
	libnghttp2.so.14 => not found
	libopenjp2.so.7 => not found
	libpng16.so.16 => not found
	libpoppler.so.53 => not found
	libssh2.so.1 => not found
	libssl.so.10 => not found
	libunistring.so.2 => not found

Hmm. Should I include libicudata.so.54 and friends? Let's see whether they are present in Ubuntu, albeit in slightly different versions:

MISSINGLIBS=$(sudo ./AppImageKit/AppImageAssistant.AppDir/testappimage $ISO ./$APP.AppDir/ 2>&1 | grep "not found" | sort | uniq | cut -d "=" -f 1 | xargs )
echo $MISSINGLIBS
for MISSINGLIB in $MISSINGLIBS ; do
  LIB=$(echo $MISSINGLIB | cut -d "." -f 1)
  echo # Suggestion for $LIB
  BASESYSTEMLIB=$(sudo ./AppImageKit/AppImageAssistant.AppDir/testappimage $ISO ldconfig -p | grep $LIB | cut -d ">" -f 2 | xargs)
  if [ -z "$BASESYSTEMLIB" ] ; then
    echo cp $(ldconfig -p | grep $LIB | cut -d ">" -f 2 | xargs) ./$APP.AppDir/usr/lib/
  else
    echo ln -s $BASESYSTEMLIB ./$APP.AppDir/usr/lib/$MISSINGLIB 
  fi
done

# Finally, build the AppImage
./AppImageKit/AppImageAssistant.AppDir/package ./$APP.AppDir/ ./$APP.AppImage
```
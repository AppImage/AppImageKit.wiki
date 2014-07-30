```
#!/bin/bash -x

set +e

VERSION=$(wget "https://www.mozilla.org/en-US/firefox/all/" -O - | grep "en-US" | grep Linux | grep -o -e "product=firefox-31.0-" | cut -d "-" -f 2 | head -n 1)

mkdir -p ./Firefox/Firefox.AppDir
cd ./Firefox

wget -c "http://download-installer.cdn.mozilla.net/pub/firefox/releases/$VERSION/linux-i686/en-US/firefox-$VERSION.tar.bz2"

cd ./Firefox.AppDir
tar xfj ../*.tar.bz2

mkdir usr
mv firefox usr/bin

find . -name default48.png -exec mv \{\} firefox.png \;

cat > firefox.desktop <<EOF
[Desktop Entry]
Name=Firefox
Icon=firefox
Exec=firefox %u
Categories=GNOME;GTK;Network;WebBrowser;
MimeType=text/html;text/xml;application/xhtml+xml;application/xml;application/rss+xml;application/rdf+xml;image/gif;image/jpeg;image/png;x-scheme-handler/http;x-scheme-handler/https;x-scheme-handler/ftp;x-scheme-handler/chrome;video/webm;application/x-xpinstall;
StartupNotify=true
EOF

cat > AppRun <<\EOF
#!/bin/bash
HERE="$(dirname "$(readlink -f "${0}")")"
"$HERE"/usr/bin/firefox $@
EOF
chmod a+x AppRun

# Try
# ./AppRun

cd ..

wget -c "http://downloads.sourceforge.net/project/portable/AppImageAssistant%200.9.3"

chmod a+x ./AppImageAssistant*
./AppImageAssistant* ./Firefox.AppDir/ Firefox.AppImage
```
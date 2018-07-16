We are not allowed to redistribute AppImages of Google Chrome, but you can easily make your own.
Run on __debian or Ubuntu__ or another deb-based distribution:

```
wget -c "https://github.com/AppImage/AppImages/raw/master/pkg2appimage"
bash -ex pkg2appimage Google_Chrome
```

Reference:
https://github.com/AppImage/AppImages/blob/master/recipes/Google_Chrome.yml
AppImages require FUSE to run. Filesystem in Userspace (FUSE) is a system that lets non-root users mount filesystems.

## Install FUSE

Many distributions have a working FUSE setup out-of-the-box. However if it is not working for you, you may need to install and configure FUSE manually.

For example, on Ubuntu:

```
sudo apt-get install fuse
sudo modprobe fuse
sudo usermod -a -G fuse $USER
```

For example, on openSUSE:

```
sudo zypper install fuse
```

## Fallback

If you don't want to install FUSE, you can either mount or extract the AppImage.

To mount the AppImage and run the application, simply run

```
sudo mount -o loop Some.AppImage /mnt
/mnt/AppRun
```
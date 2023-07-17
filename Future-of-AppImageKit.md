1. Create new repository https://github.com/AppImage/appimagetool
    - [x] Copy appimagetool code from AppImageKit (w/o runtime, AppRun)
    - [x] Implement static building of main binary on Alpine Linux for releases
    - [x] Build mksquashfs statically as part of the build pipeline
    - [ ] Build desktop-file-utils statically as part of the build pipeline
    - [x] Release AppImages for architectures amd64, i386, armhf, aarch64
    - [x] Maintain old CLI (i.e., no fancy changes for now!)
1. Set up https://api.appimage.org/releases
1. Review type2-runtime repository and bring it into a state which allows for development and releases by distributions, too
2. Make new appimagetool download suitable type-2 runtime automatically from GitHub releases during runtime (unless user specifies custom binary)
3. Move `AppRun.c` to pkg2appimage and add a big fat warning "Please do not use this outside of pkg2appimage" to the source code (deadline: December 2023)
4. Talk to OBS folks about how they can build appimagetool from its new home (and, more importantly, build different runtimes and make them available to appimagetool)
5. Create migration guide for users to help them adopt the new URLs and workflows
6. Rename current `master` in AppImageKit to `old` and add a new `main` branch that informs users about the changes
7. To be discussed: Consider moving AppImage specification from its own dedicated repository into AppImageKit
8. Move appimagetool to C++ and drop all GLib/GIO related dependencies (keeping CLI compatible, may get higher priority over time)
9. Develop new commandline user interface for appimagetool (we might want to rediscuss which language to use then)
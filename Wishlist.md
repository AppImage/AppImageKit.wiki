As many excellent apps you will find in the AppImage format, you may still miss personal favorite.

What should you do?

1. Please understand that this project develops AppImageKit, a collection of tools __for application developers__ that enables them toto create their own AppImages for end users ("upstream packaging")

2. Open feature requests with the respective upstream projects (example: https://bugzilla.mozilla.org/show_bug.cgi?id=296568), or - _much better_ (if you are a developer and know how to do this) - pull requests that create an AppImage (example: https://github.com/qpdf/qpdf/pull/161). [Here is a template](https://github.com/probonopd/linuxdeployqt#sending-pull-requests-on-github) that you may use.
3. Point them to `linxudeployqt` (especially its examples section) and the [AppImage Wiki](https://github.com/AppImage/AppImageKit/wiki/)
4. Mention the project's willingness to help if they are running into trouble.

As for the AppImage project, we do help _interested upstream projects_ to _create_ AppImages if they are running into trouble. Due to resource limitations, however, we __cannot__:
* Support application end users wishing to convert an existing application into an AppImage if none of the application's developers is interested in collaborating
* Create an maintain AppImages for application projects if none of the application's developers is interested in taking over AppImage maintainership

__PLEASE NOTE:__ We do not develop AppImages. We simply provide application developers with the tools to do so and support them in creating AppImages. So if you would like an AppImage to be made for your favorite application, please ask the project that makes the application to provide an AppImage.

For reference, you may open your favorites in the list below, ideally with a link to the issue tracker in which you opened a feature request with the respective application project.

## Wishlist

__Adding projects here and hoping that this will make AppImages magically appear will do nothing.__ Please be sure to read and understand the text above before adding applications here.

Name | Done? | Description | Link to upstream issue or pr |
---|---|---|---|
Firefox||Web browser, high demand for an AppImage|https://bugzilla.mozilla.org/show_bug.cgi?id=296568 (please add a comment there if you are interested)|
podofo||CLI utils to process PDF files||
ImageMagick||CLI utils to process images|https://github.com/ImageMagick/ImageMagick/pull/858|
MuPDF||lean and fast PDF/EPUB/XPS/... viewer|https://github.com/ArtifexSoftware/mupdf/pull/4|
mutool (by MuPDF)||CLI utils to process PDF files||
QPDF||CLI tool to process PDF files||
poppler-utils||CLI utils to process PDF files||
ippsample||CLI utils to develop+test IPP Everywhere implementations||
tabula (by TabulaPDF||CLI util to extract tables as CSV from PDF files||
GhostPDL||CLI tools to generate and process PostScript, PCL and PDF files||
htmldoc||CLI tool to convert HTML docs to PostScript or PDF||
epm||CLI and GUI tool(s) to package software into many different established formats||
rasterview||viewer for 2 specific formats: CUPS-raster and PWG-raster (used for printing||
Blender||3D rendering software||
Zathura||lean and fast PDF and EPUB viewer||
Pandoc||CLI tool -- Swiss Army Knife for document format conversions||
FontForge||Font editing and processing application]||
asciinema||Utility to record on replay work in the terminal (good for demos)||

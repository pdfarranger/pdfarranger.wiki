### Recommended
- [Libreoffice Draw](https://www.libreoffice.org/discover/draw/) allows you to edit page contents
- [paperwork](https://gitlab.gnome.org/World/OpenPaperwork/paperwork) (Great for document archival, features scanning, OCR, tagging, powerful full text search)
- [GNOME / Document Scanner · GitLab](https://gitlab.gnome.org/GNOME/simple-scan) (Best tool for manual duplex scanning imo)
- qpdf-cli
- scanimage (cli based scanning)
- [Inkscape](https://inkscape.org), Vectorial drawing software. Nice for creation and editing of single-page PDFs
- [Gimp](https://www.gimp.org), Photo retouching, image composition and image authoring. Nice for improvement of poor quality scanned image.

### Give it a try
- [Censor](https://codeberg.org/censor/Censor) can redact PDF files based on functions of the pymupdf library. ([Flathub](https://flathub.org/en/apps/page.codeberg.censor.Censor))
### Other
- pdf-stapler [hellerbarde/stapler: A small utility making use of the pypdf library to provide a (somewhat) lighter alternative to pdftk](https://github.com/hellerbarde/stapler) (Command line only, based on PyPDF2. qpdf could be a better alternative)

### @dreua's opinion
PyPDF and its forks are not maintained and the libraries as well as all tools using them should be avoided when possible. Sooner or later you will have a PDF where PyPDF fails. Switching from PyPDF2 to pikepdf (based on qpdf) was one big step in making PDF Arranger a long term success. [Update: This is based on my assessment around 2021, there seems to be new development and the situation around PyPDF may have improved in the meantime.]

Paperwork is quite impressive and a great tool for a "paperless (home-) office". Make sure you use the latest version (2.x)!
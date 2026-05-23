Version 1.14.0
## Supported features
* Open one or several PDF documents
* Visually see all PDF pages side by side
* Zoom in/out
* Reorder PDF pages by drag and drop & copy and paste
* Reverse order
* swap odd/even pages
* Move or copy pages between instances of PDF Arranger
* Rotate pages (in 90 degree steps)
* Delete pages
* Duplicate pages
* Add blank pages
* Crop white borders (automatically)
* Crop margins (by dragging markers with mouse)
* Hide margins (by dragging markers with mouse)
* Resize pages (in % or mm)
* Generate and split booklet
* Import images (convert image to PDF)
* Extract text or image from a page to clipboard
* Explode into images (add all images in page as new separate pages)
* Split pages
* Merge pages (to one sheet)
* Add margins (with `Merge Pages` or `Page Size`  dialog)
* Paste page as overlay or underlay onto another page
* Paste as odd or even pages
* Select pages (all, odd, even, same file, same format, range, invert, deselect)
* Edit metadata
* Save all to a PDF file
* Export some of the pages to one or more PDF documents
* Export to png and jpeg images
* Export to rasterized pdf
* Undo and redo
* Search of text in PDF
* Print
* Fullscreen and Zoom fit
* Light or dark theme
* Customization of keyboard shortcuts
* Translated into several languages

## General

**Open PDF documents**
* Open: Opens the files in a new empty instance
* Import: Append the pages to the end of current instance
* Drag and drop files from a file manager
* Copy and paste file paths from a file manager

**Add pages**
* Drag and drop pages from another instance
* Copy and paste (also between instances)

**Image support**
* Requires img2pdf
* Added images are converted to PDF pages
* img2pdf >= 0.4.2 supports transparent images

**Save**
* Saves all to a PDF file

**Export**
* Save some of the pages to one or more PDF files
* A number at the end of the filename will be incremented at every export

**Scroll horizontally**
* Shift + scroll mouse wheel (when page can’t fit window horizontally)

**Scroll vertically with page row steps**
* Hold Alt key while scrolling mouse wheel

**Pan view**
* Click and hold mouse wheel and drag mouse

**Zoom**
* Ctrl while scrolling mouse wheel
* Click zoom in/out on headerbar
* Keyboard +/-

**Toggle Zoom fit**
* Double-click a page or press key f

**Toggle fullscreen**
* F11

**Select pages**
* Click on a page, then hold shift and click on another page. The page range will be selected.
* Hold shift and navigate with keyboard (left, right, up, down, page up, page down, home, end)
* Click between pages and drag mouse. The range will be selected.
* Ctrl + a selects all. Ctrl + shift + a deselects all

**Add margins**
* Option 1: With `Merge pages` dialog, set columns and rows to 1, set margin in mm.
* Option 2: With `Page Size` dialog, select `Fit to paper`, set `Fit mode` to `Crop & Add margins`, increase width or height to add margins.

## Customization of keyboard shortcuts

You can change the default keyboard shortcuts. To do so, set `enable_custom` to `true` and edit the shortcuts in `config.ini` in the `[accelerators]` section.

*   For Linux: `~/.config/pdfarranger/config.ini`
*   For Windows installer version: `C:\Users\username\AppData\Roaming\pdfarranger\config.ini`
*   For Windows portable version, the file is located in the same folder as pdfarranger.exe. Optionally, this file can be removed. The application will then use the same config file location as in the installer version.

## Set custom language

Language can be selected in the `Preferences` dialog. (PDF Arranger > 1.9.2)

## Preserving outlines (bookmarks) and links
* The preferences dialog includes the option `Preserve document information from the first file opened` (PDF Arranger >= 1.14.0).
  * When checked, it uses the document properties, including outlines and links, from the first file opened (requires pikepdf >= 8.0).
  * When unchecked, it merges outlines from all documents.

However, these properties will be lost after the following actions:
* Changing page size, if the page contains links. (Note: Pages that serve as destinations for outlines or links can still have their size changed.)
* Generating and splitting booklets.
* Merging pages.
* Hiding margins.
* Pasting as overlay or underlay.

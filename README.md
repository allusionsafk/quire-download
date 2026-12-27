# Quire

Turn a PDF or EPUB into printable sheets, covers and binding instructions. By [ALLUSIONS](https://allusions.pages.dev/). See the [Quire product page](https://allusions.pages.dev/quire/) for examples and product details.

New to this? Print the [free eight-page practice booklet](https://allusions-quire.pages.dev/practice/), use the [booklet and signature calculator](https://allusions-quire.pages.dev/tools/booklet-calculator/), or read how to print [a PDF](https://allusions-quire.pages.dev/learn/print-pdf-book-at-home/) or [an EPUB](https://allusions-quire.pages.dev/learn/print-epub-as-a-book/) as a book. They work without Quire.

## Download Quire 1.2.5

**[Download Quire.exe](https://github.com/allusionsafk/quire-download/releases/download/v1.2.5/Quire.exe)** · Windows 10/11, 64-bit · 78,406,304 bytes (about 78 MB)

[Release v1.2.5](https://github.com/allusionsafk/quire-download/releases/tag/v1.2.5) | [SHA256SUMS.txt](https://github.com/allusionsafk/quire-download/releases/download/v1.2.5/SHA256SUMS.txt) | [All releases](https://github.com/allusionsafk/quire-download/releases)

The download above is pinned to this exact version. No installer is needed.

**Using 1.2.3 or older? Please update** if your PDFs have highlights, notes, stamps or filled-in forms. Those versions leave them out of the print files. Version 1.2.2 can also replace a PDF or guide with the same name in the folder you export to.

### Verify before running

Quire is currently unsigned, so Windows may show a publisher or SmartScreen warning. Keep Windows security protections enabled. Do not run a file if its origin or integrity is uncertain.

To check the download, open PowerShell in the folder where you saved `Quire.exe` and run:

```powershell
Get-FileHash -LiteralPath '.\Quire.exe' -Algorithm SHA256
```

The expected SHA-256 for v1.2.5 is:

```text
5bd279141c520c060f1254bad9fab4f3e37e4ad033a6078f5b5b56947f054ade
```

If the hash differs, do not run the executable. Compare against the checksum on the exact release page and download again from that release if necessary. A matching hash confirms that the bytes match the published asset; it is not a digital signature or a guarantee of safety.

## New in 1.2.5

**See where your files go**
- Settings shows the output folder and says whether you chose it. "Use default" goes back to one folder per book.
- If the folder already has files with the same name, Quire tells you which new file to print. The old ones are still kept.
- "Open folder" says so when the folder has been moved or deleted, and the cover page has the button too.

**Know what happened to a print**
- Quire now follows a job after it is sent: how many sides are done, whether the printer has stopped, or that it did not print and the reason Windows gives. Before, it said "Sent" and nothing more.
- When you print to a PDF, Quire tells you when the file is finished.

**Easier to read**
- Long folder paths, printer names and file names are no longer cut short on the Book page at the normal window size. On small windows the print area scrolls, so messages stay in view.

## New in 1.2.4

**Notes and form fields are printed**
- Highlights, notes, stamps and filled-in form fields in a PDF now appear in the print files. Earlier versions left them out without a warning. Items marked as hidden or screen-only stay off the paper.
- The preview shows form fields, and automatic cropping no longer cuts them off.

**Quire checks its own work**
- After each export, Quire compares every page with the original and tells you if something is missing, out of place or too close to the paper edge. Your files are ready to use while it checks.

## New in 1.2.3

**Your files are safer**
- Exporting no longer replaces files that are already in the folder. If a name is taken, Quire saves the new file beside it as "Name (2).pdf". This covers print PDFs, guides and covers made during an export.
- If an export with several volumes stops partway, a note lists the volumes that finished.

**Books come out right**
- Automatic cropping measures every page. Before, it checked at most 400, so a wider page in a longer book could lose its edges.
- EPUB books with a title page now work on PCs with an older Microsoft WebView2. If WebView2 is missing, Quire says what to install.
- The sheet limit per volume now holds for EPUBs, for several PDFs at once, and when blank flyleaves are added.
- The print guide gives each volume its own instructions.
- Automatic scaling fits every page inside the printer's printable area.

**Covers and printing**
- Covers fold neatly over a range of spine widths, since a glued book rarely matches the estimate.
- You can save a set of covers for several volumes and use it again.
- Calibration sheets also check vertical size.
- Cancelling a print job now says so, and a saved book shows its preview when you open it.

## New in 1.2.2
- Turn on "Book title in each label" (Book > Marks) and every printed sheet says which book it belongs to, to help distinguish sheets from different books.

## New in 1.2.1
- Two-piece covers can print on photo paper that's glossy on one side only. Fold arrows, glue areas and short instructions are printed only on the parts the finished book hides, so the front, spine and back stay clean.
- A separate glue guide prints on plain paper: lay each cover piece face down on it to see where the glue goes and in what order.
- Choose "Two-piece printing" in the cover studio: one side (new) or both sides (the glue map printed on the back, as before).

## New in 1.2.0
For EPUB books:
- Book styles, page sizes from A6 to Royal (with trim marks), text and heading fonts, chapter heading styles, drop caps.
- Page numbers (i, ii, iii… then 1 at chapter 1) and running heads, left off blank, title and chapter-opening pages.
- Book parts you can tick: half title, title page, copyright page, dedication, epigraph, contents with real page numbers, acknowledgments, about the author, notes pages, colophon.
- Print only some chapters (from / to) with a volume name on the title page.
- A "What went into the book" report says what was added, what was skipped and why.

## New in 1.1.0
- Cover studio takes your own finished cover PDF (back on the left, front on the right), or a separate back cover.
- A search box for cover art, and a card showing the title and author Quire read from your book.
- Rotated PDF pages no longer print blank, and print files are much smaller.
- Quire stops before printing if the printer's own Booklet or Multiple Page setting is on.

## Third-party parts

Quire includes PDFium, WebView2, WPF UI and other parts under their own licences. See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

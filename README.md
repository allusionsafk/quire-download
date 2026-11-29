# Quire

Turn a PDF or EPUB into printable sheets, covers and binding instructions. By [ALLUSIONS](https://allusions.pages.dev/). See the [Quire product page](https://allusions.pages.dev/quire/) for examples and product details.

## Download Quire 1.2.2

**[Download Quire.exe](https://github.com/allusionsafk/quire-download/releases/download/v1.2.2/Quire.exe)** · Windows 10/11, 64-bit · 78,102,766 bytes (about 78 MB)

[Release v1.2.2](https://github.com/allusionsafk/quire-download/releases/tag/v1.2.2) | [SHA256SUMS.txt](https://github.com/allusionsafk/quire-download/releases/download/v1.2.2/SHA256SUMS.txt) | [All releases](https://github.com/allusionsafk/quire-download/releases)

The download above is pinned to this exact version. No installer is needed.

### Verify before running

Quire is currently unsigned, so Windows may show a publisher or SmartScreen warning. Keep Windows security protections enabled. Do not run a file if its origin or integrity is uncertain.

To check the download, open PowerShell in the folder where you saved `Quire.exe` and run:

```powershell
Get-FileHash -LiteralPath '.\Quire.exe' -Algorithm SHA256
```

The expected SHA-256 for v1.2.2 is:

```text
fdb426bf72502e4ce1566fd0fd3be7db55888b0df212f4a736c9c807be407d6a
```

If the hash differs, do not run the executable. Compare against the checksum on the exact release page and download again from that release if necessary. A matching hash confirms that the bytes match the published asset; it is not a digital signature or a guarantee of safety.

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

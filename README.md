# File Packer

Put one file inside a single HTML page. Open that page anywhere and the original file downloads. Nothing is uploaded, everything runs in the browser.

## Use it

1. Open `index.html` in a browser.
2. Drop a file on the page, or choose one.
3. Optionally set a password. With a password the file is encrypted with AES-GCM (key from PBKDF2, 210,000 rounds), and whoever opens the packed page must type the same password.
4. Press **Pack file**. You get a page named `your-file.packed.html`.
5. Send that page however you like. Opening it downloads the original file, after the password if one was set.

The packed page checks the file against its SHA-256 checksum before downloading, so a damaged copy is reported instead of silently saving a broken file.

## Notes

- Packed pages are about one third larger than the original file.
- Files over 50 MB work, but packing and opening them can be slow, and some mail apps refuse attachments that large.
- If a download does not reach your Downloads folder (this happens inside some embedded panels), use **Open packed page** and save that tab, or **Copy packed HTML** and paste it into a new `.html` file.
- Keyboard: Enter on the drop area chooses a file, Ctrl+Enter packs, Escape clears.
- The theme choice is remembered on the device.

## Privacy

No server, no uploads, no tracking. The file never leaves the device that packs it, and the packed page works offline.

## Licence

MIT. See [LICENSE](LICENSE).

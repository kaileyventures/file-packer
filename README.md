<p align="center">
  <img src="banner-v2.svg" alt="File Packer" width="100%">
</p>

<p align="center">
  <a href="https://kaileyventures.github.io/file-packer/"><img src="https://img.shields.io/badge/try_it_live-kaileyventures.github.io-14532d?style=flat-square" alt="Try it live"></a>
  <img src="https://img.shields.io/badge/runs_in-your_browser-18201a?style=flat-square" alt="Runs in your browser">
  <img src="https://img.shields.io/badge/uploads-none-18201a?style=flat-square" alt="No uploads">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-18201a?style=flat-square" alt="MIT license"></a>
</p>

<h3 align="center">Put one file inside a single HTML page.<br>Open that page anywhere and the original file downloads.</h3>

<p align="center">
  <a href="https://kaileyventures.github.io/file-packer/"><b>Open File Packer</b></a>
</p>

---

## What is this?

Sometimes the easiest way to send a file is as a web page. File Packer takes one file, any type, and packs it into a single `.packed.html` page. Whoever opens that page gets the original file back as a download. No account, no server, no app to install on either side.

Everything happens in the browser. The file never leaves the device that packs it, and the packed page works offline too.

## How it works

1. Open [File Packer](https://kaileyventures.github.io/file-packer/) and drop a file on the page, or choose one.
2. Set a password if you want one, add a short message, and name the packed page. All three are optional.
3. Press **Pack file**. You get a page named `your-file.packed.html`, unless you gave it your own name.
4. Send that page however you like: email, chat, a USB stick, anything. On a phone, the **Share** button hands it to your apps where the browser allows that, with the password in the text.
5. Opening it downloads the original file. With a password set, it asks for the password first.

## Features

| | |
|---|---|
| **Any file type** | Documents, photos, zips, installers. One file at a time. |
| **Optional password** | The file is encrypted with AES-GCM. The key comes from your password through PBKDF2 with 210,000 rounds, so guessing is slow work. |
| **Checksum check** | The packed page verifies the file against its SHA-256 checksum before downloading. A damaged copy says so instead of quietly saving a broken file. |
| **Nothing uploaded** | No server, no tracking, no analytics. Packing and unpacking both happen on the device. |
| **Works offline** | Save `index.html` once and use it without a connection. Packed pages work offline as well. |
| **Message on the page** | A short note shown to whoever opens the packed page. Anyone with the page can read it, password or not. |
| **Your own page name** | Name the packed page yourself. The `.html` ending is added for you. |
| **Share and copy password** | After packing, share the page from your phone where the browser allows it, or copy the password to send it separately. |
| **Image preview** | Pick an image and see a thumbnail. On the packed page, the preview shows only after the right password. |
| **Wrong password tries** | The packed page shows how many tries are left, then makes you wait 30 seconds. That limit lives on that page only. The real protection is the encryption. |
| **Dark and light** | Follows a toggle, and remembers your choice on the device. |
| **Keyboard friendly** | Enter on the drop area chooses a file, Ctrl+Enter packs, Escape clears. |

## Passwords and checksums, in plain words

Without a password, the file is simply stored inside the page, encoded as text. Anyone who opens the page gets the file. That is fine for sending, it is not secrecy.

With a password, the file is encrypted before it goes into the page. The password itself is never stored anywhere, not in the page, not on a server. Whoever opens the page types the password, the browser rebuilds the key from it, and only the right password unlocks the file. Forget the password and the file stays locked. There is no reset, because there is nobody to reset it with.

Either way, the page carries a SHA-256 checksum of the original file. Before downloading, it checks the unpacked file against that checksum. If even one byte changed on the way, you get a clear error instead of a corrupt file.

## Run it locally

No build step, no dependencies. One file does everything.

```bash
git clone https://github.com/kaileyventures/file-packer.git
cd file-packer
```

Then open `index.html` in any modern browser. That is the whole setup. You can also just download `index.html` on its own and keep it wherever you like.

## Honest limits

- A packed page is about one third larger than the original file. That is the cost of storing binary data as text inside HTML.
- Big files work, but past roughly 50 MB packing and opening get slow, and many mail apps refuse attachments that large anyway.
- One file per page. For a folder, zip it first, then pack the zip.
- Some embedded panels block downloads without saying so. If a packed page does not reach your Downloads folder, open File Packer in your browser and pack again there.
- A packed page has no online link of its own. It is a file, so sharing means sending the file itself. Some Android browsers refuse to share `.html` files, and there the Share button falls back to sharing the text while you attach the file by hand.
- A password protects the file, not the fact that a file exists. The packed page still shows the original file name and size.

## Privacy

There is no backend to send anything to. No uploads, no accounts, no cookies, no tracking scripts. The only thing stored on your device is your theme choice.

## License

MIT. See [LICENSE](LICENSE). Use it, change it, ship it.

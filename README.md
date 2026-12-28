<img src="inpost.svg" width="96" alt="inPOST logo">

# inPOST

A photo viewer for sorting through a shoot. I wrote it because the programs I tried were not fast enough at flipping through large photos and zooming in to check them.

I usually come back with 500 to 1,000 photos. This is how I use it:

1. Go through everything and mark the bad ones for deletion: focus, composition, exposure, awkward expressions. About half go.
2. Go through again and star the ones with potential. That leaves 40 or 50.
3. Run Face-Off, which shows two photos at a time and asks which is better. It ranks them the way chess players are ranked.
4. Open the RAW files of the top ones and retouch them in another editor.

This page has the downloads. The source code is not public, but the framework it is built on is: [ZAppFrame](https://github.com/azvenigo/ZAppFrame).

## Download

Get it from [Releases](https://github.com/azvenigo/inPOST/releases/latest).

- **Windows**: take the zip, extract it and run `inPOST.exe`. The exe is signed by Alexander Zvenigorodsky.
- **Linux** (x86-64, glibc 2.39 or newer): `chmod +x` the file and run it.
- **Mac**: coming very, very soon.

It is one file and there is nothing to install. It starts out read-only, so you can look around before letting it move or delete anything. Keep a backup of your photos.

## What it does

- Loads the next and previous photos ahead of time, so changing photos is immediate, also with very large files.
- Right-click zooms to 100% where the mouse is, and back.
- `Del` marks a photo for deletion and `1` makes it a favorite. Nothing is deleted until you have seen the whole list and said so.
- Favorites and rejects are moved to subfolders of the shoot, so other programs see the same sorting. Files are not renamed.
- Keeps the JPEG, RAW and Photoshop versions of a photo together.
- Crops, rotates and adjusts photos. Cropping a JPEG does not recompress the rest of it.
- Uses two or three monitors: `Alt+2` puts the folders and thumbnails on the second one, and `Alt+3` gives each its own.
- Imports from a card into dated folders, and exports resized JPEGs.
- Opens JPEG, PNG, GIF, BMP, TGA, HDR, PNM, SVG and PSD, and on Windows PDF, and HEIC with Microsoft's HEVC Video Extensions. RAW files are shown by the JPEG inside them, and open in your RAW editor.

`F1` in the app has the guide and every key.

## Privacy

There is no account and there are no ads. inPOST asks its website for a newer version when it starts. Usage statistics are off unless you turn them on. The [privacy notice](PRIVACY.txt) has the details.

## Price

Free for personal use, and for schools and registered non-profits. Business use, including paid work by freelancers, needs a [license](https://buy.polar.sh/polar_cl_qw05Cu0VNvXzYjyjgJMRFJMp0Beg7NTrEFSzl2HDnBk): $29 once per person, after a free 30-day trial.

If you like it you can [leave a tip](https://ko-fi.com/azvenigo).

## Problems and questions

Open an issue here, use Send feedback in the app's Help, or write to inpost@azvenigo.com.

[License](LICENSE) · [Privacy notice](PRIVACY.txt)

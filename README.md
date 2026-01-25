<h1 align="center">NOTFLIX ANDROID</h1>
<p align="center">f@#k netflix use notflix a tool which search magnet links and stream it with peerflix in VLC Android, based in notflix by bugswriter</p>

### How does this work?

This is a shell script. It uses TPB API to get the magnet link and get the magnet link.
After this it use [peerflix](https://github.com/mafintosh/peerflix) to stream the video from magnet link.
For scraping script use curl, jq, tr, and other tools in termux, then it automatically plays it using VLC.

## Requirements

* [Termux](https://termux.dev)

* nodejs, jq, curl. In termux `pkg i nodejs-lts jq curl`

* [VLC](https://www.videolan.org/vlc/download-android.html)

* [peerflix](https://github.com/mafintosh/peerflix) - A tool to stream torrent. `npm install peerflix -g`

* modify torrent-stream to use termux /tmp folder instead of Android one. `nano ../usr/lib/node_modules/peerflix/node_modules/torrent-stream/index.js` change in line 36 `/tmp` to `../usr/tmp`

## Installation

### cURL
cURL **notflix** to your **$PATH** and give execute permissions.

```sh
$ curl -sL "https://raw.githubusercontent.com/mgueji/notflix-android/android/notflix" -o /data/data/com.termux/files/usr/bin/notflix
$ chmod +x /data/data/com.termux/files/usr/bin/notflix
```
- To update, just do `curl` again, no need to `chmod` anymore.
- To uninstall, simply remove `notflix` from your **$PATH**, for example `rm -f /data/data/com.termux/files/usr/bin/notflix

## License
This project is licensed under [GPL-3.0](https://raw.githubusercontent.com/Illumina/licenses/master/gpl-3.0.txt).


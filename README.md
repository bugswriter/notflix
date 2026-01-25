<h1 align="center">NOTFLIX ANDROID</h1>
<p align="center">f@#k netflix use notflix a tool which search magnet links and stream it with peerflix in VLC Android, based in notflix by bugswriter</p>

### How does this work?

This is a shell script. It uses TPB API to get the magnet link.
After this, it uses [peerflix](https://github.com/mafintosh/peerflix) to stream the video from magnet link.
The scraper script uses curl, jq, tr, and other tools in termux, then, it automatically plays it using VLC.

## Requirements

* [Termux](https://termux.dev)

* nodejs, jq, curl. In termux `pkg i nodejs-lts jq curl`

* [VLC](https://www.videolan.org/vlc/download-android.html)

* [peerflix](https://github.com/mafintosh/peerflix) - A tool to stream torrent. `npm install peerflix -g`

* modify torrent-stream to use termux /tmp folder instead of Android's one. `nano ../usr/lib/node_modules/peerflix/node_modules/torrent-stream/index.js` change in line 36 `/tmp` to `../usr/tmp`

## Installation

### cURL
cURL **notflix** to your **$PATH** and give execute permissions.

```sh
$ curl -sL "https://raw.githubusercontent.com/mgueji/notflix-android/android/notflix" -o /data/data/com.termux/files/usr/bin/notflix
$ chmod +x /data/data/com.termux/files/usr/bin/notflix
```
- To update, just do `curl` again, no need to `chmod` anymore.
- To uninstall, simply remove `notflix` from your **$PATH**, for example `rm -f /data/data/com.termux/files/usr/bin/notflix

## Usage

`notflix query`

For example, to watch a TV show use `notflix Show Name s01e01` were s01 is the season number and e01 is the episode number, this will start playing the first result on the search from TPB.org that usually is the best, you can also add the resolution `notflix Show Name s02e03 1080p` for better results.

## License
This project is licensed under [GPL-3.0](https://raw.githubusercontent.com/Illumina/licenses/master/gpl-3.0.txt).


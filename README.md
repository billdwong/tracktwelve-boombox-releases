# Track Twelve Boombox

Software that turns a Raspberry Pi into a music player. Wire one to your amplifier or your
television, and it plays your own music collection in that room. Choose the music from its page in a
browser, from the television, or with the Boombox Remote app.

It plays from a Track Twelve Library, or from one of several Subsonic music servers. More about it:
https://tracktwelve.app/boombox.html

This repository holds the downloads. The source is not published for now.

## What you need

- A Raspberry Pi 3A+, 3B+ or 4 with 64-bit Raspberry Pi OS (Debian 13)
- An amplifier, powered speakers or a television to play through
- A Track Twelve Library, or a server such as Navidrome

## Install

On the Pi:

```
wget -O /tmp/boombox.deb https://github.com/billdwong/tracktwelve-boombox-releases/releases/latest/download/tracktwelve-boombox_arm64.deb
sudo apt install /tmp/boombox.deb
```

Then open the address it prints in a browser on the same network. If the Pi is plugged into a
television, add the screen, which shows your music there:

```
wget -O /tmp/screen.deb https://github.com/billdwong/tracktwelve-boombox-releases/releases/latest/download/tracktwelve-boombox-screen_arm64.deb
sudo apt install /tmp/screen.deb
```

[The user guide](guide.md) has the rest: sound, libraries, passwords, remotes and what to do when
something is wrong.

## Update

The Boombox does not update itself, or say when there is a new version. The same two lines install
the newest one, and it keeps its settings. To hear of new versions, press **Watch** on this page and
choose **Custom**, then **Releases**.

Each release has a `SHA256SUMS` file, to check a download against.

## Questions

support@tracktwelve.app

## License

MIT: see [LICENSE](LICENSE), which does not cover the Track Twelve and Boombox names and artwork.
Work by other people inside the packages is listed in
[THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

# Track Twelve Boombox user guide

A Boombox is a Raspberry Pi that plays music from your library through its own sound card, and is
driven from a phone or a browser. It needs no screen: everything can be done from its page, from the
Boombox Remote app, or from Track Twelve. Plugged into a television, it can show the library there
too (see [A screen on a television](#a-screen-on-a-television)).

The guide has three parts. **Setting up** is for whoever has the Pi in front of them. **Listening**
is for everyone in the house, and stands on its own. **Looking after it** is for when something
needs changing or has gone wrong.

## Part 1: Setting up

### What you need

- A Raspberry Pi 3A+, 3B+ or 4. A 3A+ needs one extra setting if it also shows the
  [screen on a television](#a-screen-on-a-television), and none for music alone.
- Raspberry Pi OS **Lite**, 64-bit, for a Boombox that is only a Boombox. The Desktop edition
  works too: the Boombox then plays through the desktop's sound, alongside it (see
  [Choose the sound](#choose-the-sound)).
- A DAC board, or the Pi's headphone jack or HDMI.
- A music library: **Track Twelve**, or a server that speaks the Subsonic API, such as Navidrome,
  gonic or Airsonic-Advanced. [Connect a library](#connect-a-library) lists the ones it has been
  tested with.

### Install it

1. Flash Raspberry Pi OS Lite (64-bit) and boot the Pi on your network.
2. If you have a DAC board, turn it on in `/boot/firmware/config.txt` with the `dtoverlay=` line
   its maker gives (`dtoverlay=hifiberry-dacplus`, for example), and reboot. A board that
   identifies itself, such as the Raspberry Pi DAC+, needs no line at all. Without a DAC the
   Boombox plays through the television, or the headphone jack, and its Status page says so.
3. On the Pi, download the Boombox and install it:

```
wget -O /tmp/boombox.deb https://github.com/billdwong/tracktwelve-boombox-releases/releases/latest/download/tracktwelve-boombox_arm64.deb
sudo apt install /tmp/boombox.deb
```

It starts straight away, and at every boot.

4. If the Pi is plugged into a television, install the screen as well, the same version. It is a
   package of its own, so a Boombox without a television carries none of it:

```
wget -O /tmp/screen.deb https://github.com/billdwong/tracktwelve-boombox-releases/releases/latest/download/tracktwelve-boombox-screen_arm64.deb
sudo apt install /tmp/screen.deb
```

   It starts by itself and shows the library on the television (see
   [A screen on a television](#a-screen-on-a-television)). It needs 64-bit Raspberry Pi OS. If you
   install only the first package with a television connected, the install says how to add this one.

### Open the Boombox's page

Open `http://<the Pi's name or address>/` in a browser, for example `http://raspberrypi.local/`. The
install prints it. It moves itself to `https://`. If nothing answers, add the port:
`http://raspberrypi.local:8090/`.

The first time, the browser warns that the connection is not private. That is the Boombox's own
certificate, which no public authority signed; the connection is encrypted all the same. Continue
once and the browser remembers. To stop the warning entirely, install a certificate of your own
on the Pi:

```
sudo tracktwelve-boombox certificate install fullchain.pem privkey.pem
```

`sudo tracktwelve-boombox certificate show` says which certificate is being served, and
`sudo tracktwelve-boombox certificate remove` goes back to the Boombox's own. Neither needs a
restart.

### A password, if you want one

A new Boombox has no password. Anybody on your home network can open its page, play music and
change its settings, which suits many homes. To keep the settings to yourself, give it one:

```
sudo tracktwelve-boombox password
```

Type it twice; it is not shown. Eight characters at least. From then on every browser asks for it,
and the Boombox Remote asks for it before it changes a setting. A browser that was open before is
asked too. Music needs no password in the Remote, unless you switch **Remotes without a code** off.

Run the same command again to change it, or if you forget it. To have none again, run
`sudo tracktwelve-boombox password -remove`. Only somebody who can get onto the Pi itself can do
either, which is the point.

Set one if guests use your Wi-Fi and you would mind them in the settings, and always if you make
the Boombox's page reachable from outside your home.

### Name it

**Settings → This Boombox → Name.** A new one is called "Boombox". Call it after the room: "Kitchen", "Bedroom". The name is
what it is called in the remotes, in Track Twelve, on the buttons that play music ("Play in Kitchen")
and on the network.

### Connect a library

There are two ways, and they end in the same place.

**From the Boombox:** **Settings → Library.** Type the server's address, a username and a
password, and press **Connect**.

- **For Track Twelve**, use your own Track Twelve account. The Boombox uses the password once to add itself
  to Track Twelve, and does not keep it: it keeps a credential of its own, which you can revoke in
  Track Twelve.
- **For any other Subsonic server**, use the account the Boombox should play as. The Boombox
  keeps that password, because it signs in with it every time. For LMS, type its API key in the
  password field.
- Tested with Navidrome, gonic, Ampache, LMS, Airsonic-Advanced, Nextcloud Music, Supysonic and
  Subsonic itself. The Boombox signs in with a token made from the password. Some of these servers
  (Ampache, Airsonic-Advanced, Nextcloud Music, Supysonic) only accept the password itself. The
  Boombox sends it to them only over HTTPS, in the request body where the server allows it, so
  connect to those at an `https://` address. A Track Twelve library is never sent your password
  this way.
- The form only appears on the Boombox's `https://` page, and a Track Twelve password is only ever
  sent to an `https://` Track Twelve, so it is never sent unencrypted.
- Use an IP address or a full name for the server. A `.local` name will not work, even though
  your browser can open it.
- If the library has a self-signed certificate, the Boombox shows its fingerprint. Compare it
  with the one your browser shows for the same address, and trust it if they match.
- Once trusted, the Boombox trusts the library's key rather than that one certificate, so the
  library can renew its certificate, or name a new address in it, without asking you again.
- If the library runs on a Mac or PC and that computer gets a new address on your network, the
  Boombox finds it again by itself within about two minutes. It looks on the network for the
  same library, and moves only to one that has the key it trusts.

**From Track Twelve:** **Settings → Boomboxes.** Track Twelve lists the Boomboxes it finds on your
network; press **Connect** beside the right one and type that Boombox's password, if it has one. Nothing is typed
on the Boombox, and no Track Twelve password is sent anywhere. Not sure which is which? Before a
Boombox is connected, Track Twelve can make it play a short tone.

Either way, the Boombox then appears on Track Twelve's **Boomboxes** page, under its room name.

### Disconnect a library

**Settings → Library → Disconnect.** Use it to move a Boombox to another account or another
library. The music stops. Any plays the library has not recorded yet are delivered first. Then the
library forgets the Boombox, and the Connect form is free again.

If the library cannot be reached, nothing changes, and the page offers **Disconnect anyway**. That
forgets the library on the Boombox straight away. The Boombox keeps trying to tell the library, and
delivers the plays it still owes, until the library answers. It also tries once more before you
connect again. Until the library has been told, the Library page lists it under **Disconnected**,
with the time it was last tried. **Stop trying** is for a library that is never coming back.

### Choose the sound

**Settings → Sound.**

- **Output:** the Boombox chooses by itself: a DAC board if there is one, then a television that
  plays sound, then the headphone jack. The page says which it is using. Choose another and it
  stays with your choice.
- **Desktop sound**, on a Pi with its desktop: the Boombox plays through the desktop's own sound,
  so a video in the browser and the Boombox can play at once. It goes wherever the desktop
  sends its sound, which you choose from the volume icon on the desktop’s taskbar, and the
  desktop's volume sits on top of the Boombox's. Without a DAC it is chosen by itself, before a television. It is not
  bit-perfect, since the desktop mixes and resamples; choose HDMI or the headphone jack directly
  for that, and nothing else can play through it while the Boombox does. Somebody has to be
  signed in to the desktop, which Raspberry Pi OS does by itself at boot.
- **Playing through a television:** with an HDMI output chosen, pressing play turns the
  television on and switches it to the Boombox. The television's HDMI control has to be on
  (Samsung calls it Anynet+, LG SimpLink, Sony Bravia Sync). It happens only when music starts,
  never when the Boombox restarts or upgrades.
- **Volume ceiling:** for a Boombox wired to an amplifier that is too loud at full volume. The
  volume control then stops there.
- **Even out the volume between songs:** on unless you switch it off. Songs from different albums
  play at about the same loudness, and an album played through keeps its own quiet and loud. It uses
  your library's measurements, so a song the library has not measured is left as it is. A change
  takes effect from the next song. With a server other than Track Twelve it depends on your files
  (see [What needs Track Twelve](#what-needs-track-twelve)).
- **Buffer:** how much of a track the Boombox reads ahead. More rides out a slow network; less
  suits a Pi with little memory.

## Part 2: Listening

### Signing in

Open the Boombox's page. If it has a password, type it: each phone and browser signs in once and
keeps its own sign-in, so signing one out, or removing it in Settings, leaves the others alone. If
it has none, the page just opens.

### Finding music

- **Artists**, **Albums** and **Playlists** are in the sidebar.
- **Songs** lists every song, filtered by the columns above it: pick a genre, then an artist,
  then an album. Click in a column and type a letter to jump there.
- **Search** finds artists, albums and songs, up to 30 of each, and says when there are more.
- **Classical** and **Musicals** appear when your Track Twelve library has them turned on. Classical
  lists composers and performers; a composer's page lists their works, and a work's page lists
  every recording of it side by side and its movements. Musicals lists shows, writers and cast. A
  movement plays from the recording you chose, and Search finds works by catalogue number too
  ("op 67", "K 551"). Wherever a classical track appears it reads "Ludwig van Beethoven: Symphony
  No. 5 — II. Andante con moto", not the tag string the file came with.

### Playing

- **Play in Kitchen** plays an album, playlist or song list from the top. **Shuffle in Kitchen**
  plays it in a random order. Play turns shuffle off.
- **A song on an album's page** plays the whole album, starting at that song, and **a movement on a
  work's page** plays the whole recording, starting at that movement. So Previous goes back through
  it, and a track trimmed outside its album plays in full. **A song anywhere else** — a playlist,
  Songs, a search — plays that song and the ones after it.
- The queue holds 5,000 songs. A longer playlist, or an artist with more, plays as far as that, and
  the page says that the rest was left out. Shuffle picks from all of an artist's albums, and from the
  first 5,000 songs of a playlist.
- **Now Playing** shows what is on, and **Queue** what comes next.
- The bar at the bottom has play and pause, previous and next, shuffle, repeat and the volume.

After a restart — an upgrade, a power cut — the Boombox comes back with its queue, on the same
track, paused where it was. Press play to carry on. It never starts playing by itself.

### The Boombox Remote app

**Settings → Remotes → Pair a Boombox Remote** shows a QR code. Scan it with the app and it
controls the Boombox without anything being typed. Whoever scans it first gets the remote, so
show it only to the phone you mean.

With **Remotes without a code** switched on, as it is on a new Boombox, any Boombox Remote on your
network can play, pause and pick music with no code at all.

Either way, if the Boombox has a password, the app asks for it before it changes a setting.

### A screen on a television

Plug the Boombox into a television's HDMI and install the screen too:

```
wget -O /tmp/screen.deb https://github.com/billdwong/tracktwelve-boombox-releases/releases/latest/download/tracktwelve-boombox-screen_arm64.deb
sudo apt install /tmp/screen.deb
```

The screen needs 64-bit Raspberry Pi OS (or Debian 13 for arm64); there is none for 32-bit.

The television shows the library with large type, like the Track Twelve app on an Apple TV, and
starts by itself when the Boombox does. It needs no password: whoever is at the screen can use
it. To take that away, unplug the television, or remove the screen's package
(`sudo apt remove tracktwelve-boombox-screen`).

| Key | On the television's remote | Does |
|---|---|---|
| Arrows | arrows | move |
| Return | OK | open, or play from that song |
| Escape or Backspace | Back or Exit | go back |
| Space | Play/Pause | play or pause |
| Page Up / Page Down | channel up / down | jump a screen |
| Volume Up / Down, or `-` and `+` | — | the Boombox's volume, in steps of 5, up to its ceiling |
| Mute | — | mute; press again for the volume it had |

A television's own volume buttons change the television's volume, not the Boombox's.

Hold Up or Down in Artists or Albums and, after a moment, a letter and a name count through
the list; let go and it goes there. Up from the top of the menu goes to what is playing, at the
top right. **Search** opens with an on-screen keyboard: the arrows and OK type, results appear
as you go, and **Search** on the keyboard goes to them.

**With no library**, the screen opens on **Connect a library**: the address and account it
was last connected with are filled in, so with the remote it is the password to type, then
**Connect**. Pressing **Connect** in Track Twelve, under Settings → Boomboxes, works as well.

**The screen's Settings** shows the Boombox's room, hostname and version, and changes these
from the sofa:

- **Library**: connect one, or disconnect the one it has. Press OK on a field to type with the
  remote on the on-screen keyboard, or type on a keyboard plugged into the Boombox. The address
  and username it was last connected with are filled in. A library with a certificate the
  Boombox does not know shows its fingerprint to check first, as the web page does.
- **Sound quality**: lossless or lossy, where the library offers the choice.
- **Screen saver**: see below.
- **System**, on a Boombox whose screen is the whole display (not one with a desktop, which has
  its own of all three):
  - **Open the text console**: shows the Pi's own login prompt on the television, for a keyboard
    plugged into the Boombox. Press **Alt+F7** there to come back to the screen. Ctrl+Alt+F1 does
    not work while the screen is showing, because the screen reads the keyboard itself.
  - **Restart the Boombox** and **Shut down**: press OK, then OK again within a few seconds (see
    [Restarting or shutting down](#restarting-or-shutting-down)).

Now Playing's background takes its colour from the album's cover, and is the Boombox's own copper
for a cover in black and white, or none.

**The screen saver.** With nothing pressed on the remote for five minutes, the screen shows
what is playing, large and moving slowly, so nothing burns into the television. With nothing
playing it shows the Boombox's mark, dimly, and after ten more minutes goes black. Any button
brings the screen back where it was, without doing anything else; Play/Pause and the skip
buttons still work as usual. Change the wait, or switch it off, in the screen's own
**Settings** (press OK on **Screen saver**) or on the Boombox's page under **Settings**.

**Turning the television off.** With nothing playing and nothing pressed for 15 minutes, the
Boombox switches the television off, but only while the television is showing the Boombox:
a television being watched on another input is never switched off. Change the time, or choose
**Never**, beside the screen saver in either Settings.

**The television's remote** works when the television's HDMI control is on: **Anynet+** on
Samsung, **SimpLink** on LG, **Bravia Sync** on Sony. If the television was showing the Boombox,
the remote works again by itself after the television is switched off and on, or the Boombox
restarts.

On a Raspberry Pi 3 with 512 MB, such as a 3 A+, add one setting, then restart:

- **For the music**, add `cgroup_enable=memory` to the end of the line in
  `/boot/firmware/cmdline.txt`, so the music keeps its memory while you browse.

And one that is optional: changing `dtoverlay=vc4-kms-v3d` in `/boot/firmware/config.txt` to
`dtoverlay=vc4-kms-v3d,cma-128` gives the graphics chip the 128 MB it needs rather than the
256 MB Raspberry Pi OS sets aside, which makes the screen's slowest moments a little quicker.

The screen says when either would help. A Pi with 1 GB or more needs neither.

On a Raspberry Pi with its desktop, the screen opens in the desktop instead.

### Sessions

A session is a place in your listening you can leave and come back to, here or on another
device. It plays in one room at a time. **Sessions** in the sidebar:

- **Save** what is playing as a session. It keeps playing.
- **Play** a session here, **Leave** it, or **Send to…** another room or device.

Sessions need a Track Twelve library.

### What needs Track Twelve

Everything above works with other Subsonic servers too, except:

| | With Track Twelve | With another Subsonic server |
|---|---|---|
| Songs | the whole library, with the column browser | not available |
| Classical and Musicals | composers, works and shows, when the library has them on | not available |
| Sessions | yes | not available |
| Sound quality | lossless or lossy, per Boombox | the server decides |
| Even volume between songs | Track Twelve measures your songs itself | only for files with ReplayGain tags, on a server that passes them on; tested with Navidrome |
| Trimmed tracks | a track's intro or tail trimmed when it plays outside its album, as set in Track Twelve | played whole |
| Plays | recorded, with how much of each track was heard | recorded, without how much was heard |

## Part 3: Looking after it

### Status

**Settings → Status** checks the library, the sound card, the audio engine, the clock, the plays
waiting to be recorded and the network advert. A green dot is fine. A red one says what is wrong
and where to fix it.

### Phones and browsers

**Settings → Remotes → Devices** lists everything that can control the Boombox: browsers and
apps that signed in, and remotes paired with a code or without one. **Remove** takes one away on
its own. The password does not change.

**Settings → This Boombox → Sign out** signs out the browser you are using.

### Where plays go

With Track Twelve, every play is recorded in your library, including how much of the track was
actually heard. With another Subsonic server, plays are sent as an ordinary scrobble, which has
no room for how much was heard. If the library cannot be reached, plays wait on the Boombox and
are sent when it comes back.

### Sound quality

**Settings → Sound → Sound quality**, with Track Twelve: lossless or lossy, for this Boombox, or
whatever the library's default is.

### Network ports and the certificate

**Settings → This Boombox.**

- **Network ports:** the page is on port 443 (HTTPS). Browsers that arrive on port 80 or 8090 are sent
  on to it, and the Boombox Remote uses 8090.
  Changing either restarts the Boombox, and anything playing stops.
- **HTTPS certificate:** which certificate is served, the names it covers and when it expires.

### Restarting or shutting down

On the Boombox's page: **Settings → This Boombox → Restart or shut down**. Choose one, then confirm.
On the television, the screen's **Settings → System** has the same two; press OK twice. Either
way the music stops. A restart takes about a minute and everything comes back by itself. After a
shutdown, unplug the Boombox and plug it back in to start it again.

If the Boombox has a password, only a device signed in with it, or the Boombox's own screen, can do
this.

### Upgrading

The Boombox does not update itself, or say when there is a new version. To update it, download and
install it again, and the screen if you have it:

```
wget -O /tmp/boombox.deb https://github.com/billdwong/tracktwelve-boombox-releases/releases/latest/download/tracktwelve-boombox_arm64.deb
sudo apt install /tmp/boombox.deb
```

It keeps its settings, its queue and its library. **Settings → Status** says which version it is.

If music is playing, the upgrade does not interrupt it. It says so, and the new version takes
over the next time the Boombox restarts:

```
sudo systemctl restart tracktwelve-boombox
```

### Removing it

`sudo apt remove tracktwelve-boombox` removes the program and keeps its settings, so a reinstall
picks up where it left off. `sudo apt purge tracktwelve-boombox` removes the settings too.

Both leave `/var/lib/tracktwelve-boombox`: the queue, the password, the phones it knows, and any
plays your library has not received yet. Disconnect the library first if you are giving the Pi
away, then purge, and delete that folder.

### When something is wrong

| What you see | What to do |
|---|---|
| Status says the sound card is busy, and names another program | Something else holds the card, usually PipeWire on the Desktop edition of Pi OS. Choose **Desktop sound** to play alongside it, use the Lite edition, or stop the program it names. |
| "Nobody is signed in to the desktop to play through" | Desktop sound is chosen and the desktop is signed out. Sign in, or choose another output. |
| "The library's music folder isn't connected" | The library's music disk is unplugged or not mounted. Plug it back in: for ten minutes the Boombox tries again by itself every 30 seconds and carries on where it stopped; after that, press play. |
| Status says no DAC was found | Add the line Status shows to `/boot/firmware/config.txt` and restart the Pi. |
| "This Boombox has no password, and it is reached here through a proxy" | Set one: `sudo tracktwelve-boombox password` on the Pi. Without a password it lets people in only from your home network. |
| "Too many wrong passwords from this device" | Wait, then try again. Each further wrong password makes the wait longer, up to fifteen minutes. The right password clears it. |
| "This Boombox cannot resolve .local addresses" | Use the server's IP address or full name. |
| "This server needs your password, and a Boombox only sends a password over HTTPS" | The server takes only the password itself. Connect to it at its `https://` address, through the proxy or certificate it is served with. |
| The library's certificate "is not the one this Boombox was set up to trust" | The library has a new key, or a different server is answering at that address. A certificate renewed with the same key doesn't do this. Check the fingerprint before trusting it. |
| "This Boombox is already set up on that library, for a different account" | Press **Disconnect** under **Settings → Library**, then connect again. If it says the library has not yet been told, wait until it answers, or remove the Boombox's key in Track Twelve, signed in as the account that holds it. |
| "Track Twelve did not accept that username and password" | Use the username and password you sign in to Track Twelve with. |
| "Track Twelve has had too many sign-in attempts for that account" | Track Twelve didn't check the password. Wait as long as it says, then try again. |
| Status says the library cannot be reached | Check that the server is running and that the address in **Settings → Library** is right. Plays wait until it is back. |

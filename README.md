# StreamPilot

One app for watching what's in your Plex and Jellyfin libraries, on **Android phones and Google TV**.
It also finds where else a movie or series can be watched, and asks for what's missing through Seerr.

This repository holds StreamPilot's releases and user guides. The source code is not published here.

**[Download the latest version](https://github.com/bwrk85/StreamPilot-releases/releases/latest)** ·
**[Install it](docs/install.md)** · **[Set it up](docs/setup.md)**

## What you need

- An Android phone or a Google TV device running Android 8.0 or newer.
- Something to watch: a Plex or Jellyfin server, yours or one a friend shares with you. Free TV and
  films work without either.

StreamPilot doesn't come with movies or series from paid services, and it isn't a Plex or Jellyfin
server. Netflix, Prime Video, Disney+ and other services always open in their own apps, with your
own subscriptions.

## What it does

| | |
|---|---|
| **One home for your libraries** | Plex, Jellyfin and friends' libraries together: Keep watching, what's new, Movies, TV shows and search |
| **Plays your media** | Built-in player with 4K to 480p quality, direct play or transcode, subtitles and audio choice, next episode |
| **Automatic failover** | If a stream drops out, playback moves to another of your libraries or a friend's and carries on from the same place |
| **Keeps your place** | Carry on where you left off, copied between your Plex and Jellyfin libraries |
| **Where to watch** | Every library and streaming service that has a title |
| **Requests** | Discover movies and series and ask for them through Seerr |
| **TV from your phone** | Send a title to a Google TV or Chromecast |
| **Live & free TV** | Antenna channels from a network tuner or TV server, free channel lists, classic films and free Australian TV apps |
| **Audiobooks and music** | From Audiobookshelf, Plex and Jellyfin, with audiobook downloads on phones |
| **Family** | Viewer profiles with ratings limits, allowed libraries and screen time, and a parental PIN |
| **Easy setup** | Copy your settings to a TV or another phone with a QR code, type them on a computer, or back them up to a file |

## Guides

1. [Install and update](docs/install.md) – phones and Google TV
2. [Set up](docs/setup.md) – Plex, Jellyfin, Seerr, your TV, and watching away from home
3. [Watching](docs/watching.md) – playback, search, requests, casting, audiobooks and music
4. [Live & free TV](docs/live-tv.md) – tuners, TV servers and free channels
5. [Profiles and parental limits](docs/profiles.md)
6. [Troubleshooting](docs/troubleshooting.md)

The same instructions are in the app under **Help** in the menu. On a TV, **Send to my phone** shows
a guide as a QR code to read on your phone.

## Privacy

StreamPilot has no ads and no StreamPilot account. It talks to the servers you connect, and to these
when the feature needs them:

| Service | Used for |
|---|---|
| plex.tv | Signing in to Plex and finding your servers |
| TMDb | Discovery, artwork, ratings and where to watch |
| Wikidata | Links that open a title in a streaming app |
| OMDb | IMDb ratings, only if you turn them on |
| GitHub | Checking for and downloading updates |
| Internet Archive | The free films |
| iptv-org, iptv-epg.org | Free channel lists and their programme guides, only if you add them |
| [ConfigBridge](https://configbridge.bwrk85.com) | Editing settings from a computer, only if you use it; settings are encrypted end to end |

Your settings and sign-ins are kept on your device. They leave it only when you copy them to another
device, save a backup, or edit them through ConfigBridge (sign-in tokens aren't sent there).

## Credits

This product uses the TMDB API but is not endorsed or certified by TMDB. Streaming availability is
data from JustWatch. StreamPilot is not affiliated with Plex, Jellyfin, Seerr, Audiobookshelf or any
streaming service.

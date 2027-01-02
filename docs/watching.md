# Watching

[← Back to the overview](../README.md)

## Home

Home starts with **Keep watching**: everything unfinished, latest first. To choose and order the
rows, open **Settings → Home rows**, or press **Choose Home rows** at the bottom of Home. A row with
nothing in it stays hidden.

Choose a row's heading, such as **Movies coming soon** or **Trending this week**, to see more of it.
Popular, trending and coming soon lists keep loading as you scroll.

## Find something

- **Movies** and **TV shows** show every library together.
- **All libraries** opens one library at a time, yours or a friend's, with sort, genre and unwatched
  filters.
- **Search everything** looks across your libraries, friends' libraries and streaming services.
- **Discover** shows popular and upcoming titles.
- In the IMDb or TMDB app, **Share** a title to StreamPilot, or paste its link into Search (phones).

A title's page shows its cast and crew. Choose someone to see what else they've been in.

## Shows

A show's episodes open on the one you're up to, each with the date it first screened and its
rating. Move up for earlier ones. Scrolling down keeps the seasons at the top of the screen.

Every season and episode is listed, even for a show you don't have, so you can read about any of
them. In a show you have, an episode you lack says **Missing**, or **Not aired yet** if it hasn't
screened. A show you don't have just lists its details, with **Request** as usual.

## Play

Press **Play** to watch from your own library. **Where to watch** lists every place that has the
title: choose a library to play it here, or a streaming service to open its app. To list the services
you pay for first, open **Settings → My streaming services** and set your country there.

While playing, press the gear at the bottom right (or the Menu button on a TV remote):

- **Quality:** Original, 4K, 1080p, 720p or 480p. A lower quality needs the server to convert the
  video.
- **How to stream:** Automatic is best. Direct play sends the file as it is, Direct stream repackages
  it, Transcode converts it.
- **Play from:** move to another library that has the title, at the same place.
- **Audio, Subtitles and Speed:** pick a soundtrack, subtitles or playback speed.

Set your defaults, preferred audio and subtitle languages, and next-episode countdown under
**Settings → Playback**. Phones keep separate choices for Wi-Fi and mobile data.

## Episode pages

Choose an episode on a show's page to open its own page: its artwork, what it's about, when it first
screened, ratings, and the resolution, audio and subtitles in your copy. From there you can play or
resume it, start it again, mark it watched or unwatched, open it in Plex or Jellyfin, or play it from
another library that has it. An episode you don't have shows its details, with nothing to play.

- **TV:** with **Play** highlighted, press **Left** or **Right** for the previous or next episode. Press
  **Down** for the other buttons, where Left and Right move between them.
- **Phone:** swipe, or tap the episode number at either side.

## Skip intro and credits

When your server has marked them, **Skip intro** and **Skip credits** appear while you watch. Tap the
button, or press **OK** on a TV remote; **Back** puts it away. Skipping the credits at the end of an
episode goes straight to the next one (if **Play the next episode** is on).

- **Plex** finds intros and credits when the server's owner has Plex Pass and has detection turned on.
- **Jellyfin** needs version 10.10 or later, with a plugin that finds them, such as Intro Skipper.

## Automatic failover

If the library you're watching from drops out, StreamPilot moves to another library that has the
title and carries on from the same place, without you doing anything. A short message names the
library it moved to.

It moves when:

- the stream stops arriving, or the buffer is about to run out,
- playback keeps stopping to buffer, or stays stuck, or
- the library doesn't answer when you press Play.

It tries your own libraries at home first, then your own over the internet, then friends'. If a
friend's copy had to start because yours hadn't answered, StreamPilot moves back to yours once it
does. A library you choose yourself isn't swapped back like this.

Failover needs the same title in at least one other connected library. To be asked instead of moved
automatically, turn off **Switch library on a drop-out** under **Settings → Playback**.

## Keep your place

With **Keep my libraries in step** on (under **Playback**), your position is copied between Plex and
Jellyfin, so their own apps pick up where you stopped. It only syncs for the account signed in on
each server. Streaming services don't share progress.

**Hide from Keep watching** takes a title off that row only; it stays in your library.

## Requests

With [Seerr connected](setup.md#seerr-requests), a title you don't have shows **Request**. See what
you've asked for under **Requests** in the menu.

## Release dates

A title your libraries don't have yet lists when it comes out, on its **Overview**: cinema, digital
and disc for a movie, and each season and the next episode for a series. Dates are for your country
where known; US dates are marked.

## Play on a TV from your phone

1. Put your phone and the TV on the same Wi-Fi.
2. Tap the cast icon at the top right and pick the TV.
3. Open a title and choose **Play on**.

A Google TV may show a code the first time; type it into StreamPilot. If StreamPilot is on the TV,
Plex and Jellyfin titles play in it, using the libraries signed in there. Otherwise they open in the
Plex or Jellyfin app. On a Chromecast without Google TV, your phone becomes the remote.

## Audiobooks

Open **Audiobooks** from the menu. **Keep listening** is at the top. The player has chapters, 15 and
30 second jumps, reading speed and a sleep timer.

- **Download** a book on a phone to listen away from home.
- **Play on TV** carries on with the book on a Google TV that has StreamPilot and the same libraries.
- **Sync audiobook progress across platforms** (under **Playback**) keeps your place between
  Audiobookshelf, Plex and Jellyfin. For Plex to remember a place itself, turn on **Store track
  progress** in the library's advanced settings in Plex.

## Music

Open **Music** to browse albums, artists and recently added, with shuffle, repeat and a queue. Music
carries on while you use other screens or apps. It streams from your servers and isn't downloaded.

## Ratings

TMDb ratings show by default, and Rotten Tomatoes with Seerr connected. For IMDb ratings, open
**Settings → Ratings** and turn them on. Series, or setups without Seerr, need a free key from
[omdbapi.com](https://www.omdbapi.com).

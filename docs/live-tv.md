# Live & free TV

[← Back to the overview](../README.md)

Open **Live & free TV** from the menu. Add channel sources under **Settings → TV sources**.

## Free films and apps

- **Free films** plays older classics and open films from the Internet Archive. The classics are
  public domain in the United States; rules elsewhere can differ.
- **Free apps** opens ABC iview, SBS On Demand, 9Now, 7plus, 10, Plex or Tubi, or finds the app in
  your store. Some ask for their own free account.

## Free channels, no tuner

In **TV sources**, choose **Free channels**, pick a country, category or language and **Add these
channels**. The lists come from the community project [iptv-org](https://github.com/iptv-org/iptv),
so not every channel works all the time. Programme guides show for the channels
[iptv-epg.org](https://iptv-epg.org) knows; very large ones, such as the United States', are left
out.

## Antenna channels

Your tuner or TV server must be switched on, and your phone or TV on the same network (or a VPN to
it).

| You have | Do this |
|---|---|
| A network tuner (HDHomeRun) | Plug in antenna and network, scan for channels in the tuner's own app, then in **TV sources** choose **Find on my network** |
| A USB tuner on Windows | Install NextPVR, add the tuner and scan. In **TV sources**, choose **TV server** and enter playlist `http://PC-ADDRESS:8866/service?method=channel.m3u` and guide `http://PC-ADDRESS:8866/service?method=channel.xmltv` |
| A USB tuner on Linux or a NAS | Install Tvheadend, add the tuner and scan. Playlist `http://name:password@SERVER:9981/playlist/channels`, guide `http://name:password@SERVER:9981/xmltv/channels` |
| Other TV software | Add its M3U playlist, and its XMLTV guide if it has one |

## Watch

Pick a channel to watch it. To change channel, press Back and pick another. On a TV, moving onto a
channel shows its guide and OK plays it. On a phone, tap a channel to see its guide, then tap again
or **Watch**. Search finds a channel by name, number, or what's on.

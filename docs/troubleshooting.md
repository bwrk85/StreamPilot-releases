# Troubleshooting

[← Back to the overview](../README.md)

| Problem | Try this |
|---|---|
| The dot in the menu is red or orange | Check the server is on. Select the dot to open **Libraries** and check the address |
| Plex says **Relay connection** and is slow | Turn on **Remote Access** in Plex, or add your server's own address under **Edit addresses** |
| A friend's Plex library won't play | StreamPilot shows Plex's reason. It may need Plex Pass or a Remote Watch Pass |
| Jellyfin or Seerr won't connect away from home | See [watching away from home](setup.md#watching-away-from-home) |
| StreamPilot changed library while playing | That's [automatic failover](watching.md#automatic-failover). Turn it off under **Settings → Playback** to be asked instead |
| Playback buffers | Press the gear and pick a lower quality, or **Play from** another library |
| A title won't play when sent to the TV | The TV plays under its own sign-in. If it can't see the title, choose casting instead |
| A live channel has no picture | Some devices can't play the older MPEG-2 video some channels use. A TV server can convert it |
| NextPVR refuses the connection | Allow other devices on the network in NextPVR's settings |
| No **Request** button | Connect Seerr, and check **Libraries that Seerr adds to** |
| Can't type on the TV | Press the centre button on the text box, or [set up from your phone](setup.md#set-up-a-tv-or-another-phone) |
| Android won't install an update | Save a backup (**Settings → Backup & restore**), uninstall StreamPilot, install the APK from [Releases](https://github.com/bwrk85/StreamPilot-releases/releases/latest) and restore. On a TV, set it up again from your phone |

Still stuck? [Open an issue](https://github.com/bwrk85/StreamPilot-releases/issues) with your device,
the version (shown at the bottom of the menu) and what happened. Don't include passwords, tokens or
your server's public address.

# Set up

[← Back to the overview](../README.md)

Open the menu, then **Settings → Libraries**. Turn on Plex, Jellyfin or both (you only need one) and
sign in. Then go to **Home**.

- **Phone menu:** the button at the top left, or swipe in from the left edge.
- **TV menu:** press Left until you're at the edge of the screen, and once more.

The dot by your name in the menu shows whether your own servers answer: green for all, orange for
some, red for none.

## Plex

1. In **Libraries**, turn **Plex** on.
2. Choose **Sign in with Plex**. A four-character code appears.
3. On your phone or computer go to [plex.tv/link](https://plex.tv/link), sign in and enter the code.
   On a TV you can scan the QR code to get there.
4. Pick your server. If you only watch friends' libraries, choose **Friends only**.
5. Leave **Friends' libraries** on to search and play what friends share with you.

**Edit addresses** changes where your own server is reached. StreamPilot tries your home network
addresses first, then the internet address, then asks Plex where the server is now, and only then
uses Plex's relay. A relay is slow, and is marked **Relay connection**.

With the same title in more than one library, [automatic failover](watching.md#automatic-failover)
keeps playing if one drops out.

Playing a friend's library away from their home may need them or you to have Plex Pass or a Remote
Watch Pass. StreamPilot shows Plex's reason when it's refused.

## Jellyfin

1. In **Libraries**, turn **Jellyfin** on, then **Add a server**.
2. Enter the server address, such as `http://192.168.1.10:8096`.
3. Choose **Use Quick Connect** and type the code into Jellyfin (your profile, then Quick Connect),
   or enter your user name and password.

For a friend's server, turn on **This is a friend's server** and use the address and account they
give you. If a server uses its own certificate, turn on **Allow a self-signed certificate**.
**Edit** on a saved server changes it without signing in again.

## Seerr (requests)

[Seerr](https://github.com/seerr-team/seerr) lets you ask for movies and series that aren't in your
libraries.

1. In **Libraries**, turn **Seerr** on.
2. Enter your Seerr address, such as `http://192.168.1.10:5055`.
3. Choose **Use my Plex login**, or sign in with a Seerr email and password or your Jellyfin login.

Sign in with your own account, so requests are recorded as yours and follow the permissions your
Seerr owner gave you. Under **Libraries that Seerr adds to**, pick where your requests land, so
titles already there have no **Request** button.

## Audiobookshelf

1. In **Libraries**, turn **Audiobookshelf** on and choose **Add a server**.
2. Sign in with your user name and password, or an API key.

Plex and Jellyfin audio libraries are sorted into audiobooks or music when first found. Change that
under **Audiobook libraries** and **Music libraries** on the same screen.

## Test your addresses

Wherever you type a server's address, **Test Primary** and **Test Secondary** try the main and the
second address on their own, so you know each one works before you save. Testing sends no password
and changes nothing. TV sources have **Test address** and **Test guide**.

An address for away from home may fail while you're on your home network.

## Tidy your libraries

- **Server names:** give two libraries with the same name your own names, such as *Sam's*.
- **Search and browsing:** leave a library, such as home videos, out of search, Movies, TV shows and
  Home. You can still open it under **All libraries**.

## Set up a TV or another phone

[Install StreamPilot](install.md) on the new device first. Both devices must be on the same Wi-Fi.

**A TV**

1. On the TV choose **Set up from my phone**. A square code appears.
2. On your phone open the menu, then **Set up another device**, and scan the code.

**A second phone**

1. On the new phone open **Set up another device** and choose **Receive on this phone**.
2. Scan its code with your first phone.

**Send everything** copies your sign-ins, profiles and settings. For someone else's TV, turn it off,
choose only what they should have, and sign in there.

A device you set up this way shares your sign-ins and can use everything your account can. To cut it
off, sign it out from Plex or Jellyfin, which may sign your phone out too.

## Type your settings on a computer (phones)

1. On a computer open [configbridge.bwrk85.com](https://configbridge.bwrk85.com). It shows a QR code.
2. On your phone open **Settings → Configure from web page**, tap **Scan QR code**, scan it and
   confirm the address.
3. Check the page and your phone show the same 4-digit matching code.
4. Change what you need, press **Save** on the page, then check the list on your phone and tap
   **Apply**.

Plex still signs in on the phone, and profiles and the parental limit are only changed there. Only
scan codes from a screen you are using yourself.

## Backup and restore (phones)

1. Open **Settings → Backup & restore**.
2. Enter a password, tap **Save backup file** and choose where to keep it.
3. To restore, tap **Restore from file**, pick it and enter its password. It replaces all settings.

A backup holds your sign-ins: without a password, anyone with the file can use your accounts. A
forgotten password can't be recovered. For a TV, restore on the phone, then set the TV up from it.

## Watching away from home

Give a server both its home address and its away address. StreamPilot tries them at once and uses
whichever answers first, then moves to the home one if it answers too.

- **Plex** usually works already, through plex.tv. If not, turn on **Remote Access** in Plex.
- **Jellyfin and Seerr:** the simplest way is a VPN such as [Tailscale](https://tailscale.com) on the
  server and your phone. Use the Tailscale address as the second address.
- A reverse proxy with HTTPS also works.
- A Cloudflare Tunnel suits Seerr, but its free plan isn't for streaming Jellyfin video.

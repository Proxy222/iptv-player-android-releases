<p align="center"><img src="logo.png" alt="IPTV Player logo" width="112"></p>

<h1 align="center">IPTV Player for Android TV</h1>

<p align="center">
<b>Your live TV channels, on your TV, with just the remote.</b><br>
Sign in with your own IPTV provider and start watching. Free, with no ads and no tracking.
</p>

<p align="center"><a href="https://github.com/Proxy222/iptv-player-android-releases/raw/main/tv.apk"><img src="download.svg" alt="Download for Android TV" height="52"></a></p>

<p align="center">
Version 0.2.0 (early test) &nbsp;·&nbsp; Android TV and Google TV, Android 8 or newer<br>
<b>Downloader code: 4934873</b>
</p>

<p align="center">
<a href="#install-it-on-your-tv">How to install</a> &nbsp;·&nbsp;
<a href="#what-it-can-do-today">What it can do</a> &nbsp;·&nbsp;
<a href="#coming-next">Coming next</a> &nbsp;·&nbsp;
<a href="https://github.com/Proxy222/iptv-player-releases">Windows version</a>
</p>

![Channel groups, channels and a small live picture](screenshots/channels.jpg)

> [!IMPORTANT]
> **The app comes without any channels.** It is only a player: you need your own login from an IPTV provider.

## Install it on your TV

1. On the TV, open **Settings > System > About** and press OK on **Android TV OS build** 7 times, until it says you're a developer. Menu names differ a little between TVs.
2. Install **Downloader** (by AFTVnews) from the Play Store and open it.
3. Type the code **4934873** and choose **Go**.
4. When it asks, allow Downloader to install apps, then choose **Install**.
5. Open **IPTV Player** and sign in with the server address, username and password from your provider.

**To update later,** choose **Update to…** above the channel groups. It appears when there is a newer version, and you stay signed in. The first time, Android asks you to allow installs from IPTV Player and may then close the app: open it and choose the update again.

**Coming from version 0.1.0?** It can't update itself yet, so repeat steps 3 and 4 once with the same code.

## What it can do today

![Full-screen live TV with the channel name](screenshots/full-screen.jpg)

- **Sign in with your provider's Xtream login.** If you have a full M3U link with your login in it, you can put that in the server box instead. Your password is stored encrypted on the TV.
- **Browse by group**, with a small live picture beside the channel list.
- **Watch live TV full screen** and change channel without going back to the list.
- **Reconnects by itself** after a dropout, and notices when the picture freezes.
- **Handles very long channel lists** without using much memory.
- **Updates from inside the app.**
- **Uses one provider connection at a time**, so it suits subscriptions that allow a single device. Leaving the app frees the connection.

### Remote control

| Button | While watching full screen |
|---|---|
| **Up / Down** or **CH + / −** | Change channel. Hold it to skip quickly. |
| **OK** | Show the channel name, or try again if a channel failed |
| **Back** | Return to the channel list; the channel keeps playing |

<details>
<summary><b>See the sign-in screen</b></summary>

![Sign-in screen](screenshots/sign-in.jpg)
</details>

## Good to know

This is an **early test version**. It was tested mostly on simulated TVs, so expect some rough edges. If a channel doesn't play, try another one first: that shows whether it's the channel or the app.

## Coming next

These are planned and **not in the app yet**:

- TV guide, channel logos and favourites
- Search, and typing a channel number
- Movies and series
- M3U and HDHomeRun playlists, and more than one playlist
- Settings

Want all of that now? The **[Windows version](https://github.com/Proxy222/iptv-player-releases)** already has a TV guide, favourites, search, movies, series and several channels at once.

## Disclaimer

IPTV Player is a media player only. It does not provide, host, sell or link to any channels, streams or subscriptions. You are responsible for making sure you have the right to watch what you add to it. The software is provided "as is", without warranty of any kind.

<sub>The pictures use made-up channels. Film images: Big Buck Bunny, © Blender Foundation, <a href="https://peach.blender.org">peach.blender.org</a>, CC BY 3.0.</sub>

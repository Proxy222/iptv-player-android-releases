<p align="center"><img src="logo.png" alt="Proxy TV logo" width="112"></p>

<h1 align="center">Proxy TV for Android TV</h1>

<p align="center">
<b>Live TV with a guide, movies and shows, on your TV, with just the remote.</b><br>
Sign in with your own IPTV provider and start watching. Free, with no ads and no tracking.
</p>

<p align="center"><a href="https://github.com/Proxy222/iptv-player-android-releases/raw/main/tv.apk"><img src="download.svg" alt="Download for Android TV" height="52"></a></p>

<p align="center">
Version 0.10.0 (early test) &nbsp;·&nbsp; Android TV and Google TV, Android 8 or newer<br>
<b>Downloader code: 4934873</b>
</p>

<p align="center">
<a href="#install-it-on-your-tv">How to install</a> &nbsp;·&nbsp;
<a href="#what-it-can-do-today">What it can do</a> &nbsp;·&nbsp;
<a href="#coming-next">Coming next</a> &nbsp;·&nbsp;
<a href="https://github.com/Proxy222/iptv-player-releases">Windows version</a>
</p>

![Home, with what you were watching and your favourite channels](screenshots/home.jpg)

> [!TIP]
> **New in 0.10.0:** a Sports page with live scores, a calendar and the channel for each game; pausing live TV for up to 30 minutes; and a small live picture that covers nothing and can be closed. Your logins, favourites and settings stay when you update.

> [!NOTE]
> **Proxy TV used to be called IPTV Player.** It is the same app: updating keeps your logins, favourites and settings.

> [!IMPORTANT]
> **The app comes without any channels.** It is only a player: you need your own login from an IPTV provider.

## Install it on your TV

1. **Turn on developer mode.** Open **Settings > System > About**, go down to **Android TV OS build** and press OK on it 7 times, until it says you're a developer. Newer Google TV devices need this before Downloader may install apps. Many older Android TVs don't, so if you can't find it, go on with step 2.
2. Install **Downloader** (by AFTVnews) from the Play Store and open it.
3. Type the code **4934873** and choose **Go**.
4. When the TV asks, choose **Settings**, turn on **Downloader** and press **Back**. Then choose **Install**.
5. Open **Proxy TV** and sign in with the server address, username and password from your provider, or choose another kind of playlist, such as an **M3U link**.

Menu names differ a little between TVs.

<details>
<summary><b>It won't install?</b></summary>

- **"Unknown sources is disabled", or Downloader isn't in the list:** developer mode isn't on yet. Do step 1 again, then step 3.
- **You closed the question by accident:** open **Settings > Apps > Security & restrictions > Unknown sources** and turn on **Downloader** there.
- **"Blocked by Play Protect":** Google shows this for some apps that don't come from the Play Store. If you downloaded the app with the code above, choose **Details > Install anyway**.
</details>

**To update later,** choose **Update to…**. It appears in the menu when there is a newer version (since 0.9.0 along the top, before that on the left), and you stay signed in. The first time, Android asks you to allow installs from Proxy TV and may then close the app: open it and choose the update again.

**Coming from IPTV Player?** The update changes the name and logo on your home screen. You stay signed in.

**Still on version 0.1.0?** It can't update itself, so repeat steps 3 and 4 once with the same code.

## What it can do today

- **Home** opens first: carry on with what you were watching, go to your favourite channels, movies and shows, and see what's new. Prefer live TV? Settings can open the app there.
- **Live TV** shows the channels in a list over the full picture.
- **TV guide** on a page of its own, with what's on now and later, channel logos and the live picture beside it.
- **Pause live TV** for up to 30 minutes and go on where you were, or choose **Go live** to return to what is on now. A pause is saved in the TV's storage and removed right after you watched it. With little free space the pause is shorter, and channels that come as HLS (`.m3u8`) can only be paused briefly.
- **Sports.** Choose your leagues and teams, and see their games with live scores, results and what is coming up. Each game says which of your channels has it, the best picture first. A **calendar** shows who your teams play each day of the month. You can hide the scores. They come from ESPN's public scoreboards, which are not an official service and may change or stop.
- **Live TV keeps playing** in a small picture while you look at movies or settings. Press Up from the menu to reach it: OK goes back to the channel, and holding OK closes it.
- **Multistream:** up to four live channels at once, from one playlist or several. You hear the one you are on, and one can be larger than the others. How many run smoothly depends on your TV and on what your provider allows.
- **Search** for channels by name, number or group, for programmes, and for movies and shows. The letters are on the screen, so the arrows and OK are all you need.
- **Channel numbers.** If your remote has number keys, type a number to go to that channel.
- **Favourites and groups.** Keep the channels you like together, and move or hide groups.
- **Movies and shows** with posters, categories, sorting, rating, story and cast, seasons and episodes, and more like it.
- **Actor pages.** Choose someone from the cast to read about them and see what else they were in, starting with what your playlist has. This needs a free key of your own from The Movie Database: **Settings** says where to get it. Without a key you see the names that your provider sends.
- **Continue watching.** Movies and episodes go on where you stopped, and the next episode starts by itself.
- **Sound and subtitle languages** for movies and episodes that have them.
- **Full-screen live TV** with what's on now and next, and a channel list on top of the picture.
- **Nine colour themes,** the same as on Windows, and a highlight colour of your choice.
- **Settings** for starting with your last channel, buffering, reconnecting, what live TV does while you browse, and more.
- **As many playlists as you like:** Xtream logins, M3U links and files, HDHomeRun tuners and Stalker portals. Stalker portals are new and have only been tried on a made-up portal, so please say how it goes with yours. Switch between them on the Playlists page. Each keeps its own favourites, groups, last channel and watch progress, and passwords, links and MAC addresses are stored encrypted on the TV.
- **Reconnects by itself** after a dropout, and notices when the picture freezes. A movie goes on from the same place.
- **Handles very long channel lists** without using much memory.
- **Updates from inside the app.**
- **Uses one provider connection at a time**, except in Multistream, so it suits subscriptions that allow a single device. Leaving the app frees the connection.

![Live TV: the channel list over the picture](screenshots/live-tv.jpg)

![The TV guide with channel logos, programmes and a small live picture](screenshots/tv-guide.jpg)

![Sports: the games of today with their scores and the channel they are on, with made-up teams](screenshots/sports.jpg)

![The sports calendar: who your teams play each day of the month](screenshots/calendar.jpg)

![Full-screen live TV with what's on now and next](screenshots/full-screen.jpg)

![Live TV paused, 12 minutes behind, with the button to go live](screenshots/paused.jpg)

![The nine themes](screenshots/themes.jpg)

![Search with the letters on the screen, and the channels and programmes it found](screenshots/search.jpg)

![Multistream: four channels at once](screenshots/multistream.jpg)

![Movies with posters, ratings and categories](screenshots/movies.jpg)

![A movie with its story and cast](screenshots/cast.jpg)

![The page of an actor, with made-up people](screenshots/actor.jpg)

### Remote control

In Multistream, the arrows choose the channel you hear, OK fills the screen with it, holding OK changes, enlarges or closes it, and Back returns to live TV.

| Button | In the channel list and the guide | Watching live TV | Watching a movie or episode |
|---|---|---|---|
| **OK** | Watch the channel | Show what's on; again for the channel list | Pause or play |
| **Hold OK** | Add to or remove from favourites; on a group, move or hide it | Add to or remove from favourites | |
| **Up / Down** | Go through the channels | Change channel | Down: buttons for sound and subtitles |
| **Left / Right** | In the guide: go through the programmes. Left also leads to the groups | Left: channel list | Skip back or forward |
| **Number keys** | Go to that channel | Go to that channel | |
| **Back** | Go to the channel that is playing | Return to the list or the guide; the channel keeps playing | Return to the movie or show |

![The channel list over full-screen live TV](screenshots/channel-list.jpg)

<details>
<summary><b>See the settings</b></summary>

![Settings](screenshots/settings.jpg)
</details>

<details>
<summary><b>See the sign-in screen</b></summary>

![Sign-in screen](screenshots/sign-in.jpg)
</details>

## Good to know

This is an **early test version**. It is tested on simulated TVs and in use on two real TVs, so on other devices expect some rough edges. If a channel doesn't play, try another one first: that shows whether it's the channel or the app.

## Coming next

Profiles for everyone at home and a phone version are planned. They are **not available yet**.

Have a PC too? The **[Windows version](https://github.com/Proxy222/iptv-player-releases)** is called Proxy TV too, with the same themes.

## Credits

Cast photos and actor pages come from [The Movie Database](https://www.themoviedb.org). This product uses the TMDB API but is not endorsed or certified by TMDB.

## Disclaimer

Proxy TV is a media player only. It does not provide, host, sell or link to any channels, streams or subscriptions. You are responsible for making sure you have the right to watch what you add to it. The software is provided "as is", without warranty of any kind.

<sub>The pictures use made-up channels, movies, shows, people and teams. Film images: Big Buck Bunny, Sintel and Tears of Steel, © Blender Foundation, <a href="https://studio.blender.org/films/">studio.blender.org</a>, CC BY 3.0.</sub>

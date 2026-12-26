<p align="center"><img src="logo.png" width="160" alt="QuinnTV logo"></p>

# QuinnTV Player

A simple player for your own IPTV service, on **Google TV**, **Amazon Fire TV** and **Windows**. Live TV with a guide, films and series, catch-up, recording, and picking up where you left off.

> QuinnTV is only a player. **It doesn't come with any channels, films or series.** You need the sign-in details (called *Xtream Codes*: a server address, username and password) from a TV service you're entitled to use.

## Download

| Your device | Download |
|---|---|
| **Google TV, Android TV or Fire TV** | Downloader code **7822660**, or [QuinnTV.apk](https://github.com/finlaymcs/quinntv/releases/latest/download/QuinnTV.apk) |
| **Windows 10 or 11 PC** | [QuinnTV-Player-Setup.exe](https://github.com/finlaymcs/quinntv/releases/latest/download/QuinnTV-Player-Setup.exe) |

What's new is on the [Releases page](https://github.com/finlaymcs/quinntv/releases).

## User guides

Step-by-step guides with pictures, to read here or print:

- [QuinnTV on your TV](guides/QuinnTV-on-your-TV.pdf) (Google TV and Fire TV)
- [QuinnTV on your PC](guides/QuinnTV-on-your-PC.pdf) (Windows)

## Set it up on a TV

You need a TV or stick with Android 7 or newer. Some newer Fire TV sticks run Amazon's *Vega OS* instead of Android, and QuinnTV won't install on those.

**1. Get the Downloader app.** On the TV, open the app store, search for **Downloader** (by AFTVnews) and install it.

**2. Let Downloader install apps.** Menu names vary a little between TVs.

- **Fire TV:** Settings → My Fire TV → Developer options → Install unknown apps → turn on **Downloader**.
  If you can't see *Developer options*, go to Settings → My Fire TV → About and press OK on your device's name seven times.
- **Google TV or Android TV:** Settings → Apps → Security & restrictions → Unknown sources → turn on **Downloader**.

**3. Download QuinnTV.** Open Downloader, type this code in the box and choose **Go**:

```
7822660
```

If you see a page counting down, wait a few seconds without pressing anything and the download starts.

The code always gets the newest version. If it doesn’t work, type this address instead: `github.com/finlaymcs/quinntv/releases/latest/download/QuinnTV.apk`

**4. Install it.** When the download finishes, choose **Install**, then **Open**.

**5. Sign in.** See [Signing in](#signing-in) below.

**Updates:** QuinnTV tells you when there's a new version. Choose **Install**. The first time, the TV asks you to allow QuinnTV to install its own updates. Your sign-in and favourites are kept.

## Set it up on a Windows PC

1. Download [QuinnTV-Player-Setup.exe](https://github.com/finlaymcs/quinntv/releases/latest/download/QuinnTV-Player-Setup.exe) and open it.
2. Windows may say **"Windows protected your PC"**. That's because the app isn't signed with a paid certificate. If you downloaded it from this page and want to go ahead, choose **More info → Run anyway**.
3. It installs by itself, opens, and adds a shortcut to your desktop.
4. Sign in, as below.

On PCs with *Smart App Control* switched on, Windows may block the app completely.

**Updates:** the PC app doesn't update itself. To get a new version, download the setup file again and open it. Your sign-in and favourites are kept.

## Signing in

| Box | What to type |
|---|---|
| **Server URL** | The address from your provider, including `http://` and any number at the end, such as `http://example.com:8080` |
| **Username** | From your provider. Capital letters matter |
| **Password** | From your provider. Capital letters matter |

The first load can take a minute if your provider has a lot of channels and films. Your sign-in is kept on your own device.

## Using it

- **Watch TV:** open **TV Guide** and press OK on a channel. Press OK again for full screen, and Back to return.
- **Choose a category (TV):** in the guide, press left to the channel’s name, then left again. What you’re watching carries on until you press OK on another channel.
- **Catch-up (TV):** channels with a ↺ by their name have it. Press left to the channel's name, then OK. Your provider decides which channels have it.
- **Record on a TV:** hold OK on what's on now, or press OK on something later. The TV has to stay on: it can't record in standby.
- **Record on a PC:** press **Record** next to a programme. QuinnTV has to stay open.
- **Find recordings:** **Recordings** on Home.
- **Remove something (TV):** hold OK on it in Continue watching or Favourites.
- **Share between devices:** on one device, go to **Settings → Sync progress → Turn on (new code)**. On the others, choose **Use a code from another device** and type that code. Keep the code to yourself: anyone who has it can see and change what's synced.

## If something isn't working

| Problem | Try this |
|---|---|
| It won't sign in | Check every letter, and that the server address starts with `http://` or `https://`. Ask your provider if the account is active |
| No channels will play | Check your internet connection. If you use a VPN, try turning it on, off, or to another location |
| One channel won't play or keeps freezing | It may be your provider. Search for another version of the same channel |
| "All connections are in use" | Your account is already playing on as many devices as it allows. Stop one and try again. Recordings count too |
| The TV won't install the app | Go back to step 2, and check there's free space on the TV |

Still stuck? [Open an issue](https://github.com/finlaymcs/quinntv/issues) and say which device you have and what happened. Issues are public, so **never post your username, password, server address or sync code**.

---

QuinnTV is named after Quinn the dog. The Windows app includes [FFmpeg](https://ffmpeg.org), which has its own licence, included with the app.

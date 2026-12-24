# Hermes

A Spotify player for Windows. This page is only for downloads; the source code is not published.

**[Download the latest version](https://github.com/vansh6959/hermes-releases/releases/latest)** (Windows, 64-bit)

## Set up

1. Create your own app at the [Spotify developer dashboard](https://developer.spotify.com/dashboard) and add this redirect URI exactly:

   ```
   http://127.0.0.1:47100/api/auth/spotify/callback
   ```

2. Download the `Hermes-Setup` file from the [latest release](https://github.com/vansh6959/hermes-releases/releases/latest) and run it. It does not need administrator rights.
3. Paste your app's client ID and client secret when the setup asks. To change them later, edit `%APPDATA%\Hermes\hermes.env` and restart Hermes.
4. Open Hermes and connect Spotify.

From version 0.4.0 Hermes tells you about new versions and installs them when you restart it. From an older version, run the newest setup once. Your keys, playlists and listening time are kept, also when you uninstall.

Playing music needs Spotify Premium. Without it you can still browse, search, like songs and build playlists.

Windows may warn about an unrecognised app the first time: choose **More info**, then **Run anyway**.

From version 0.3.0 Hermes is all rights reserved: you may download it and use it personally, but not copy, change or share it. See [LICENSE](LICENSE). Versions up to 0.2.2 were released under the MIT License.

Hermes is not made or endorsed by Spotify. Third-party credits are in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

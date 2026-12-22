# Hermes

A Spotify player for Windows. This page is only for downloads; the source code is not published.

**[Download the latest version](https://github.com/vansh6959/hermes-releases/releases/latest)** (Windows, 64-bit)

## Set up

1. Download the zip and extract the whole folder.
2. Create your own app at the [Spotify developer dashboard](https://developer.spotify.com/dashboard) and add this redirect URI exactly:

   ```
   http://127.0.0.1:47100/api/auth/spotify/callback
   ```

3. Rename `hermes.env.example` to `hermes.env`, keep it next to `Hermes.exe`, and fill in your `SPOTIFY_CLIENT_ID` and `SPOTIFY_CLIENT_SECRET`.
4. Run `Hermes.exe` and connect Spotify.

Playing music needs Spotify Premium. Without it you can still browse, search, like songs and build playlists.

Windows may warn about an unrecognised app the first time: choose **More info**, then **Run anyway**.

Hermes is not made or endorsed by Spotify. Third-party credits are in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

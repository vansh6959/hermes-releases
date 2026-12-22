# Third-party notices

Hermes itself is proprietary (see `LICENSE`). It depends on third-party software, fonts and services that keep their own terms.

## Adapted source code

- **Siri Wave** — `src/components/player/SiriWave.tsx` is adapted from “Siri Wave” by 40973894 on 21st.dev (<https://21st.dev/@40973894/components/siri-wave>), MIT License. The original GLSL wave equations are preserved; Hermes adds playback-state time control, a muted tint, transparency and an output-level uniform.
- **Efferd UI** — the scroll-aware floating header pattern in `src/hooks/useScroll.ts` and the progressive blur in `src/components/ui/ProgressiveBlur.tsx` are adapted from Efferd UI (<https://github.com/sshahaider/efferd-ui>), MIT License, Copyright (c) 2025 sshahaider. Both patterns are also published in the Efferd library on 21st.dev.
- **shadcn/ui and dark.design** — the taskbar follows their floating-dock, tooltip and spacing conventions. No shadcn package, registry asset or dark.design asset is included.

## Lyrics in English letters

- **kuromoji.js** 0.1.2 — Japanese readings, Apache License 2.0, Copyright 2014 Takuya Asano, Copyright 2010-2014 Atilika Inc. and contributors. It includes the mecab-ipadic-2.7.0-20070801 dictionary; its notice ships with the app in `node_modules/kuromoji/NOTICE.md`, together with the licence.
- **any-ascii** 0.3.3 — ISC License, Copyright (c) 2020-2025, Hunter WB.

## Fonts

Inter, Inter Tight and Instrument Serif are distributed under the SIL Open Font License 1.1. The WOFF2 files are self-hosted in `public/fonts/`.

## Services and content

- **Spotify** — search, library, playback and playlist data come from the Spotify Web API and the Spotify Web Playback SDK. Spotify remains the playback provider. Users must supply their own Spotify Developer app credentials. Spotify's terms and brand guidelines apply to its data, artwork and service.
- **LRCLIB** — timed and plain lyrics are requested from the public LRCLIB API (<https://lrclib.net>). lyrics.ovh is used as a plain-text fallback. Lyrics remain the property of their respective rights holders.
- **Artwork** — bundled artwork in `public/artwork/` was created for this repository. Album and artist images loaded at runtime come from Spotify's image CDN. No commercial audio is included.

## Runtime and libraries

The app uses Next.js, React, Zustand, Zod, Tailwind CSS, lucide-react, clsx and tailwind-merge under their respective open-source licenses. The packaged Windows build bundles a castLabs Electron for Content Security runtime (Electron/Chromium and their third-party licenses) plus the Widevine CDM, which is proprietary to Google. No Node.js installation is required for the packaged build.

## MIT License

Applies to Siri Wave and Efferd UI, under the copyright of their authors named above:

> Permission is hereby granted, free of charge, to any person obtaining a copy
> of this software and associated documentation files (the "Software"), to deal
> in the Software without restriction, including without limitation the rights
> to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
> copies of the Software, and to permit persons to whom the Software is
> furnished to do so, subject to the following conditions:
>
> The above copyright notice and this permission notice shall be included in all
> copies or substantial portions of the Software.
>
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
> IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
> FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
> AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
> LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
> OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
> SOFTWARE.

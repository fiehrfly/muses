# muses

> Free and open-source music libraries for video editing. Curated for creators who want to ship without licensing landmines.

`muses` is a community-maintained index of music libraries you can legally use in your video projects — from public-domain catalogs to platform-bound libraries like YouTube's Audio Library and Instagram's music tool.

Every entry tells you the three things that actually matter:

1. **Do you need an account?** (And which platform's account.)
2. **Can you use it commercially?** (Ads, client work, monetized videos.)
3. **Do you have to attribute?** (And where the credit has to go.)

If something here is wrong, outdated, or missing — see [the CTA at the end](#contribute-a-resource).

---

## How to read this index

| Symbol | Meaning |
| --- | --- |
| 🆓 | No account required, downloadable files |
| 🔐 | Account required (free) |
| 💼 | Commercial use allowed without an upgrade |
| ✍️ | Attribution required |
| 🎯 | Platform-locked (you can only use the music *on that platform*) |
| ⚠️ | License has a gotcha — read the source page before you ship |

Categories below are sorted from **most portable** (use anywhere) to **most platform-bound** (use only inside one app).

---

## Public domain & permissive (use anywhere, no account)

These are the safest libraries. Download, drop into your edit, ship.

| Library | License | Commercial | Attribution | Notes |
| --- | --- | --- | --- | --- |
| [Pixabay Music](sources/pixabay-music.md) | Pixabay License | 💼 yes | not required | Closest thing to a "no strings" library. ⚠️ extra rules if you redistribute on Spotify/Apple Music. |
| [Mixkit](sources/mixkit.md) | Mixkit Free License | 💼 yes | not required | Free music + free SFX, no account needed for the free tier. |
| [Free Music Archive (FMA)](sources/fma.md) | mostly CC (varies per track) | varies | ✍️ varies | Filter by CC0/CC-BY. Check each track's license. |
| [ccMixter](sources/ccmixter.md) | Creative Commons (varies) | varies | ✍️ usually | Remix-friendly. Read each track's CC tag. |
| [Musopen](sources/musopen.md) | Public domain recordings | 💼 yes | not required | Classical music — public domain compositions, public domain recordings. |
| [Internet Archive — Audio](sources/internet-archive.md) | varies (PD, CC, custom) | varies | varies | Huge catalog. License is per-item — verify before using. |
| [Free Music Public Domain](sources/free-music-public-domain.md) | Public domain | 💼 yes | not required | Curated PD tracks. Smaller catalog but easy to filter. |
| [OpenGameArt — Music](sources/opengameart.md) | CC0 / CC-BY / GPL (varies) | varies | ✍️ varies | Aimed at game devs but works for video. Per-track license. |
| [DOVA-SYNDROME](sources/dova-syndrome.md) | DOVA license (free use) | 💼 yes | not required (recommended) | Japanese free-music site. Big catalog, very creator-friendly. |
| [THE3FORMULA](sources/the3formula.md) | THE3FORMULA Standard Royalty-Free Music License | 💼 yes | not required | $3 per track. Worldwide, perpetual, non-exclusive license for permitted creative projects. |

## Free with attribution (download, credit the artist)

Free for commercial use, but you have to credit the artist in your description / credits.

| Library | License | Commercial | Attribution | Notes |
| --- | --- | --- | --- | --- |
| [Incompetech (Kevin MacLeod)](sources/incompetech.md) | CC-BY 4.0 | 💼 yes | ✍️ required | The single most-used free music catalog on YouTube. Specific credit format required. |
| [Bensound (Free License)](sources/bensound.md) | Bensound Free | 💼 yes | ✍️ required | Free tier requires "Music: Bensound.com" credit. Paid tier removes that. |
| [Uppbeat (Free tier)](sources/uppbeat.md) | Uppbeat Free | 💼 limited | ✍️ required | 🔐 Free account required. Specific track credit + monthly track-use limits on the free tier. |
| [Jamendo Music](sources/jamendo.md) | CC (track-level) | varies | ✍️ usually | Personal use is free w/ attribution. Commercial requires a Jamendo Licensing purchase. |
| [Chosic — Free Music](sources/chosic.md) | CC (curated from FMA/Bensound/etc.) | varies | ✍️ varies | Aggregator with great filters by mood/genre. Per-track license. |

## Tied to an account (free, but you have to log in)

These are free, but you have to authenticate. Some of them only let you *use* the music inside their platform — see "🎯 platform-locked".

### YouTube Audio Library 🔐 🎯

- **Account needed**: any Google / YouTube account (creator channel recommended)
- **Where to access**: [studio.youtube.com](https://studio.youtube.com) → Audio Library
- **Two license modes**: standard YouTube Audio Library license (no attribution required) **or** CC BY 4.0 (attribution required)
- **The catch**: Tracks under the standard license are licensed **for use on YouTube only**. Using them on Instagram, TikTok, podcasts, or your website violates the terms. CC BY tracks are portable.
- **Details**: [sources/youtube-audio-library.md](sources/youtube-audio-library.md)

### Instagram / Meta Sound Collection 🔐 🎯

- **Account needed**: a Facebook / Meta Business Suite account (the Sound Collection lives at [business.facebook.com/creatorstudio](https://business.facebook.com/creatorstudio))
- **What it is**: ~9,000+ tracks Meta has cleared for use **in content posted to Meta platforms** (Instagram, Facebook, Reels).
- **The catch**: Personal Instagram accounts get the *full* Instagram music library (chart music, trending audio) for non-commercial Reels/Stories. **Business** accounts only get the smaller, commercially-cleared Meta Sound Collection. **Creator** accounts sit in between.
- **Workaround commonly used**: download the Sound Collection track, edit it into your video externally, then upload — this gives you a portable file but you're still bound by Meta's terms about where it can be used.
- **Details**: [sources/instagram-meta-sound.md](sources/instagram-meta-sound.md)

### TikTok Commercial Music Library 🔐 🎯

- **Account needed**: a TikTok For Business account
- **Where**: [ads.tiktok.com](https://ads.tiktok.com) → Creative Center → Commercial Music Library
- **The catch**: Free for branded / business content **on TikTok**. Not licensed for use off-platform.
- **Details**: [sources/tiktok-commercial.md](sources/tiktok-commercial.md)

### Facebook Sound Collection 🔐

- Same library and same login as the Meta Sound Collection above — [sources/meta-sound-collection.md](sources/meta-sound-collection.md).

## Attribution-required but creator-friendly (with caveats)

| Library | License | Notes |
| --- | --- | --- |
| [NCS (NoCopyrightSounds)](sources/ncs.md) | NCS license | ✍️ Free with attribution **for non-monetized** content. Monetized YouTube videos technically need the paid NCS license. Read the terms — this is misunderstood constantly. |
| [Audionautix](sources/audionautix.md) | CC-BY 3.0 | ✍️ Credit Jason Shaw / Audionautix.com. Royalty-free. |
| [Soundimage.org](sources/soundimage.md) | Custom free license | ✍️ Credit Eric Matyas. Big game/video catalog. |
| [Free Music for Filmmakers (Kai Engel et al.)](sources/free-music-filmmakers.md) | CC-BY 4.0 (varies) | ✍️ Filmmaker-focused catalog. |

## Free trials worth knowing about (paid services with a usable free tier)

Listed for completeness. These are *not* free libraries, but they have a free tier or free trial you can use to ship one project.

- **Epidemic Sound** — 30-day free trial, then paid. Subscription license persists for content created during a paid period.
- **Artlist** — free trial, paid otherwise.
- **Soundstripe** — free trial, paid otherwise.
- **Storyblocks** — free trial as part of Storyblocks bundle.

We don't index these in detail because their licensing is a moving target. See `sources/paid-with-trial.md`.

---

## Quick recipes

**"I want to post the same video to YouTube, Instagram, and TikTok."**
Use a library from the "Public domain & permissive" section — Pixabay Music or Mixkit are the safest. Platform-locked libraries (YouTube Audio Library standard tracks, Meta Sound Collection, TikTok Commercial Music) will get you a strike or a takedown if you cross-post.

**"I'm running a business / brand account on Instagram."**
Stick to the Meta Sound Collection (business-cleared) or import a Pixabay / Mixkit track yourself. The full chart-music Instagram library is *not* licensed for business use, even though the app may let you select it.

**"I'm a YouTube creator who runs ads."**
YouTube Audio Library (standard license) is the path of least friction *on YouTube*. For attribution-style CC tracks (Incompetech, CC BY YT library tracks), put the credit in your video description.

**"I want one file I can drop into my video-studio pipeline."**
Pick from Pixabay Music, Mixkit, Incompetech, or FMA (CC0 filter). All four give you a downloadable file with portable license terms.

---

## Per-source detail files

Every library above has a corresponding markdown file in [`sources/`](sources/) with:

- Direct URL
- Exact license name and link to the legal text
- Whether an account is required, and which platform
- Whether attribution is required, and the exact credit format
- Whether commercial use is allowed
- Whether music is downloadable or stream-only
- Best for: what kind of video content
- Last-verified date

If you fork this repo, the `sources/` folder is the easiest place to add new entries — one file per library.

---

## Related projects

- [`video-studio`](https://github.com/fiehrfly/video-studio) — the editing pipeline this index was built to support (drop-a-video, get a finished edit).

---

<a id="contribute-a-resource"></a>

## Contribute a resource

**Want me to add a music library to this index?**

You have three options — pick whichever is least friction for you:

1. **Open a Pull Request** — copy [`sources/_template.md`](sources/_template.md), fill it in, and link it from this README. See [`CONTRIBUTING.md`](CONTRIBUTING.md) for the one-page guide.
2. **Open an Issue** — use the ["Suggest a resource"](.github/ISSUE_TEMPLATE/suggest-a-resource.md) template. Drop the URL and any license details you know; I'll do the rest.
3. **Message me directly** — find me on GitHub at [@fiehrfly](https://github.com/fiehrfly) or comment on any commit / discussion in this repo and I'll add it.

The goal is to make this the **first place** a video creator looks when they need a track they can legally use. If you know a source that isn't here yet, please add it — every contribution makes the next creator's life easier.

---

## License

The contents of this repository (the index, descriptions, and metadata) are licensed under **CC0 1.0 Universal** — public domain dedication. Use it however you like.

The music libraries themselves are licensed by their respective owners under the terms documented in each `sources/*.md` file. Always verify the per-track license before publishing — licenses change, tracks get pulled, and metadata can drift.

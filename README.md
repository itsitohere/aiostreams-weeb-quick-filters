# SeaDex & Tier Filters

Quick filters for anime and quality: SeaDex picks, release tiers T1–T5+, Japanese audio, English dub, plus debrid vs usenet in one click.

## What it does

Adds 10 weeb-approved (me lmao) quick filter pills to the AIOStreams stream list so you can narrow results to the best releases without digging through everything.

| Button | Matches |
|---|---|
| **SeaDex** | Releases flagged by SeaDex, including "SeaDex Best" |
| **Japanese Audio** | Releases tagged Japanese or Dual Audio, plus releases with no language tag (usually the original Japanese) |
| **English Dub** | Releases tagged English, Dual Audio or Dubbed |
| **T1** | Top-tier groups: BD, Web, Remux, UHD Bluray, HD Bluray, Asian |
| **T2** | The same categories, tier 2 |
| **T3** | The same categories, tier 3 |
| **T4** | BD and Web only, tier 4 |
| **T5+** | BD tiers 5–8 and Web tiers 5–6 |
| **Debrid** | Real-Debrid, AllDebrid, Premiumize, Debrid-Link, TorBox, Offcloud, EasyDebrid, Debrider, PikPak, put.io, Seedr |
| **Usenet** | AIOStreams usenet, Easynews, NzbDAV, AltMount, NNTP, StremThru Newz |

## How it works

- **SeaDex** checks the `seadex` field, which AIOStreams fills in from SeaDex for anime titles.
- **Japanese Audio** and **English Dub** check the `languages` field. That holds the language tags AIOStreams reads from the release name (and the real audio tracks, when it has checked the file).
- **T1–T5+** check the `rseMatched` field. They match the names your Ranked Stream Expressions assign, like `BD T1` or `Web T2`.
- **Debrid** and **Usenet** check the `service` field, using AIOStreams' service IDs (`realdebrid`, `premiumize`, `easynews`, etc.).

## Setup

1. Import Tamtaro's Complete SEL Setup first, so your RSEs use the tier naming above. In AIOStreams: About → Get Started → Browse a Setup → Tamtaro Complete SEL Setup.
2. In AIOStreams, open Settings → Playback → Versions → Quick filters and add the pack in one of these ways:
   - **Browse the community**, find **SeaDex & Tier Filters** and press **Add**.
   - Paste `https://cdn.jsdelivr.net/gh/itsitohere/aiostreams-weeb-quick-filters@main/list.json` under **Packs** and press **Add**.
   - Or import the contents of [`list.json`](list.json) as your own filters, if you want to edit them.

   A pack added either of the first two ways stays up to date when the filters change. Imported filters don't.
3. Open a title. The buttons show up above the streams.

## What to expect

- A button shows only streams that match, so an empty result usually means no matching RSE tag, language or service, not a bug.
- SeaDex picks never get a tier tag in Tamtaro's setup, so the best release for a show is under **SeaDex**, not **T1**. Check SeaDex first.
- SeaDex needs AIOStreams' SeaDex filter turned on (Filters → Miscellaneous) and only tags anime. It works for P2P torrents as well as debrid.
- Most fansub releases don't say "Japanese" in their name, so **Japanese Audio** also counts releases with no language tag. On non-anime titles that means it can show untagged English releases too.
- Dual Audio releases show up under both **Japanese Audio** and **English Dub**.
- **English Dub** includes anything tagged "Dubbed", which on anime is nearly always English.
- T4 only covers BD and Web. There's no Remux or UHD tier 4. **T5+** covers the lower BD and Web tiers.
- TorBox streams always count as Debrid, even when they're TorBox usenet. AIOStreams' own service always counts as Usenet, even when it's streaming a torrent.
- Missing a service? Add its service ID to the regex in the Debrid or Usenet filter.

## Credits

- [Viren070](https://github.com/Viren070/AIOStreams), the **GOAT**, for creating AIOStreams.
- [Tamtaro](https://github.com/Tam-Taro/SEL-Filtering-and-Sorting) for the Complete SEL Setup template these filters are built around.
- [Vidhin05](https://github.com/Vidhin05/Releases-Regex) for the Releases-Regex patterns behind the tier tags, which Tamtaro's template uses.

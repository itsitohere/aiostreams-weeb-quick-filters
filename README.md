# SeaDex & Tier Filters

Quick filters for anime and quality: SeaDex picks, release tiers T1–T5+, Japanese audio, English dub, plus debrid vs usenet in one click.

## What it does

10 weeb-approved (me lmao) quick filter pills to cut straight to the good releases.

| Button | Matches |
|---|---|
| **SeaDex** | SeaDex picks, including "SeaDex Best" |
| **Japanese Audio** | Japanese, Dual Audio or untagged (usually the original Japanese) |
| **English Dub** | English, Dual Audio or Dubbed |
| **T1** | Top tier: BD, Web, Remux, UHD Bluray, HD Bluray, Asian |
| **T2 / T3** | Same categories, tier 2 / 3 |
| **T4** | BD and Web, tier 4 |
| **T5+** | BD tiers 5–8, Web tiers 5–6 |
| **Debrid** | Real-Debrid, AllDebrid, Premiumize, Debrid-Link, TorBox, Offcloud, EasyDebrid, Debrider, PikPak, put.io, Seedr |
| **Usenet** | AIOStreams usenet, Easynews, NzbDAV, AltMount, NNTP, StremThru Newz |

They check the `seadex`, `languages`, `rseMatched` and `service` fields.

## You'll need

- **SeaDex:** SeaDex Integration on (Filters → Release checks)
- **T1–T5+:** RSEs with Vidhin05's tier names (`BD T1`, `Web T2`…). Tamtaro's Complete SEL Setup or Vidhin's Regexes, both under Home → Featured setups.
- **Everything else:** nothing extra

## Setup

Settings → Playback → Quick Filters → Edit → Browse the community → **SeaDex & Tier Filters** → Add.

Or paste `https://cdn.jsdelivr.net/gh/itsitohere/aiostreams-weeb-quick-filters@main/list.json` under **Packs**, or import [`list.json`](list.json) to edit the filters yourself. Added as a pack, it updates on its own. Imported JSON doesn't.

## Good to know

- An empty button means nothing matched, not a bug.
- SeaDex picks don't get a tier tag, so the best release is under **SeaDex**, not T1. It only tags anime.
- Japanese Audio counts untagged releases, so on non-anime it can show English ones too.
- Dual Audio shows under both Japanese Audio and English Dub.
- TorBox always counts as Debrid, and AIOStreams' own service always counts as Usenet.
- Missing a service? Add its ID to the Debrid or Usenet regex.

## Credits

- [Viren070](https://github.com/Viren070/AIOStreams), the **GOAT**, for AIOStreams
- [Tamtaro](https://github.com/Tam-Taro/SEL-Filtering-and-Sorting) for the Complete SEL Setup
- [Vidhin05](https://github.com/Vidhin05/Releases-Regex) for the Releases-Regex tier patterns
- **Claude**, my unpaid intern, for writing this README and not once asking what a SeaDex is

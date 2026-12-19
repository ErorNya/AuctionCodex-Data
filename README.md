<div align="center">
  <img src=".github/logo.svg" width="96" alt="Forever Flip" />

  <h1>Forever Flip community data</h1>

  <p><a href="https://discord.gg/4GCQkCXE2S">Discord · EN / UA</a> — help and scan partners / допомога та партнери для сканування.</p>

  <p>Full auction house scans of WoW Forever, shared by players through the
  <a href="https://github.com/ErorNya/ForeverFlip">Forever Flip</a> addon.</p>

  <a href="https://github.com/ErorNya/ForeverFlip-Data/actions/workflows/aggregate.yml"><img src="https://img.shields.io/github/actions/workflow/status/ErorNya/ForeverFlip-Data/aggregate.yml?label=aggregate" alt="Aggregate" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/data-CC0%201.0-f5b52e" alt="CC0 1.0" /></a>
</div>

## Current client compatibility

The current stable client is [Forever Flip 0x36 + Sync 0xAD](https://github.com/ErorNya/ForeverFlip/releases/tag/v3.6.0).
The public Sync helper downloads community summaries without a site account. Its separate site-price
route is limited to seven daily slots. This repository still contains community scan summaries and
full scans, not the private site price packs.

## What is here

| Where | What | Use |
|---|---|---|
| Releases `raw-YYYY-MM-DD` | **Full scans, unchanged**: every auction of a full scan, in scan order, one `.ffr.gz` file per scan | Any analysis: prices, sales, sellers' behaviour, history |
| [`shared/`](shared) | Up to 12 published summaries per auction house, an index and [market status](shared/status.json) | Downloaded by the Forever Flip Sync helper for the addon |
| [`registry/scans.jsonl`](registry/scans.jsonl) | One line per archived scan with file, auction house, time, uploader, SHA-256, seal, status (`trusted`, `pending`, `confirmed`, `unconfirmed`, `disputed`) and confirming scans | Choosing scans for an analysis |
| [`registry/uploaders.json`](registry/uploaders.json) | Trusted and banned accounts | Maintained by hand |

Players upload with issues titled **Scan upload: ...** that point to a secret gist. [A
workflow](.github/workflows/aggregate.yml) runs on each such issue and every 30 minutes: it checks the
scan, archives it, and publishes confirmed scans in the summaries. It commits and pushes the
registry and summaries before acknowledging accepted uploads and closing their issues. If
processing or publishing fails, accepted issues stay open for a later retry.

Forever markets use `shared/<realm>-<faction>.txt`. Retail markets use a separate folder
per region, for example `shared/retail-eu/<realm>-Server.txt`. A registry entry for Retail
includes the market. Check the newest published time in that market's `status.json` before
using a summary. An archived scan may still be awaiting confirmation.

## Full scan format (`.ffr.gz`, FFR1)

A gzip-compressed UTF-8 text. The first line is a header, then one line per auction, in the order the
server listed them (the order the auctions were created):

```
FFR1|<realm>-<faction>|<unix time>|<realm>|<faction>|<addon version>|<auctions>|<seal>
<itemID>,<count>,<buyout>,<minBid>,<bid>,<timeLeftBand>,<own>,<kind>,<name>
```

| Field | Meaning |
|---|---|
| `itemID` | Item ID |
| `count` | Units in the auction (stack size) |
| `buyout` | Buyout of the **whole** auction in copper, `0` for bid-only |
| `minBid`, `bid` | Minimum bid and current bid in copper |
| `timeLeftBand` | `0` under 30 minutes, `1` up to 2 hours, `2` up to 12 hours, `3` longer |
| `own` | `1` for the uploader's own auction, when the server tells |
| `kind` | `c` commodity, `i` item, `g` gear; empty while the game had not loaded the item |
| `name` | Full item name, for gear only (random endings such as "of the Bear" are told apart by name) |

An empty line is an auction the game could not read. The seal is the checksum the addon computed
while reading the scan (`compute_seal` in `ffscan.py`). Read the files with the
[`ffscan.py`](https://github.com/ErorNya/ForeverFlipSync/blob/main/ffscan.py) module of the
Sync repository (`decode_raw`).

## Summary format (FF1)

One scan per line: `FF1|<scope>|<time>|<key>,<usual>,<cheapest>,<units>;...` with numbers in base 36 and
`%`, `,`, `;`, `|` in item keys written as `%XX`. Keys are `c:<id>`, `i:<id>` or
`g:<id>:<lower-case name>`. The usual price is the cheapest price of the 2% price bucket that reaches
30% of the listed units.

## Contributing scans

1. Install [Forever Flip](https://github.com/ErorNya/ForeverFlip) and turn on **Settings → Sharing →
   Keep scans for Forever Flip Sync**.
2. Take a complete **Full scan** and use `/reload` or log out to save it. In Sync, check **Game**.
   Downloading community summaries and seven-day site prices requires no sign-in.
3. If you want to contribute publicly, choose **Data sources → GitHub → Sign in** in Sync.
   Use a GitHub account at least seven days old. Signing in through Sync enables **Share my full
   scans publicly**. Turn it off to stop future uploads. The issue links your GitHub account
   to the scan. A secret gist linked from a public issue is visible to others.

Sync and the aggregator check the scan's seal, format, age and values. Trusted uploads skip
peer confirmation. Other scans need an independent scan of the same house within three hours
with at least half the auctions in common. Only agreeing items can enter the summary. Scans
without confirmation after 24 hours stay in the archive. The history check can mark a scan
`disputed` and withhold its prices. See
[Safeguards](https://github.com/ErorNya/ForeverFlip/blob/main/docs/community.md#safeguards).

## License

The [CC0 1.0 dedication](LICENSE) applies to published community scans and summaries
to the extent their contributors hold rights in them. It does not waive anyone else's
rights or grant rights to account records, personal identifiers, game assets, private
journals or the separate Blizzard API feed. Only submit scans you can share publicly
under CC0. Keep credentials and personal information out of uploads.

The project's original workflow code in this revision uses [GNU GPL version 3 only](LICENSE-CODE).
The [aggregator](https://github.com/ErorNya/ForeverFlipSync) runs from its separate source
repository under the terms of the version checked out. Running it does not put its output under
the GPL. World of Warcraft is a trademark of Blizzard Entertainment. This project is independent.

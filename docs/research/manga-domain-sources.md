# Keeping a manga/manhwa/manhua/webtoon blocklist current

Researched 2026-11-30. Counts are measured on that date with the commands described inline.

## TL;DR

- **The existing `update-keiyoushi` recipe is broken.** `index.min.json` is now a 2-entry stub ("Outdated App", "Update to Mihon 0.20.1+") pointing at `keiyoushi.github.io` and `mihon.app` ([index.min.json](https://raw.githubusercontent.com/keiyoushi/extensions/repo/index.min.json)). Running `just update-keiyoushi` today would shrink `keiyoushi-domains.txt` from 1,307 lines to 2. The real data moved to `index.json` (and `index.pb`) when the repo branch was reinitialized on 2026-08-13 ([commit 34f8d063](https://github.com/keiyoushi/extensions/commit/34f8d063), [repo.json](https://raw.githubusercontent.com/keiyoushi/extensions/repo/repo.json)).
- **No ready-made manga category list exists among the big DNS lists**, except UT1's `manga` category (652 entries, stale, mixes in anime). Hagezi Anti-Piracy (64k entries) overlaps only 23 of ~2,900 manga registrable domains.
- **Reader-app source repos are the best machine-readable source.** Keiyoushi + Kotatsu + HaruNeko + Aidoku give ~3,100 hostnames.
- **Keyword discovery finds the long tail** (single-series fan sites, numbered mirrors). Tranco top-1M alone adds ~570 domains not in any app repo.
- **Recommended pipeline:** ~3,700 exact hostnames (≈4,300 with UT1), refreshed daily, plus regex rules in the blockers that support them.

## 1. Reader-app extension repos

| Source | Machine-readable file / field | Hostnames (2026-11-30) | Change rate |
|---|---|---|---|
| Keiyoushi (Mihon/Tachiyomi, Suwayomi uses the same extensions) | [`index.json`](https://raw.githubusercontent.com/keiyoushi/extensions/repo/index.json) → `.extensionList.extensions[].sources[].homeUrl` + `.mirrorUrls[]` | 1,866 (1,762 registrable) from 1,723 extensions / 2,830 sources | 61 index commits in Nov 2026; ~75 "domain" commits/month in [extensions-source](https://github.com/keiyoushi/extensions-source/commits/main) |
| Kotatsu parsers | Kotlin source only: `MangaParserSource.X, "domain"` and `ConfigKey.Domain("…")` | 1,182 from 2,466 `@MangaSourceParser` | Original [KotatsuApp/kotatsu-parsers](https://github.com/KotatsuApp/kotatsu-parsers) archived; successor [Gekkoushi/plugin-source](https://github.com/Gekkoushi/plugin-source) last commit 2026-09-13; forks are fragmented |
| HaruNeko (HakuNeko successor) | TypeScript source: `super('id', 'title', 'https://…', Tags…)` in [`web/src/engine/websites/*.ts`](https://github.com/manga-download/haruneko/tree/master/web/src/engine/websites) | 772 | 100+ commits/month, 13 "domain" commits in Nov |
| Aidoku (iOS) | [`index.min.json`](https://raw.githubusercontent.com/Aidoku-Community/sources/gh-pages/index.min.json) → `.sources[].baseURL` | 195 | 62 commits in Nov ([repo](https://github.com/Aidoku-Community/sources)) |
| Komikku | [cuong-tran/manga-repo](https://github.com/cuong-tran/manga-repo) `index.json`, same format as Keiyoushi | ≈ Keiyoushi (1.78 MB, same build) | mirrors Keiyoushi |
| Paperback | [inkdex/extensions `versioning.json`](https://raw.githubusercontent.com/inkdex/extensions/master/0.9/stable/versioning.json) | 68 sources, **no URL field** (domain only in description text) | — |
| Cubari | It is a proxy, not a source list | block `cubari.moe`, `proxy.cubari.moe` | — |

**Overlap:** Kotatsu adds 830 and HaruNeko 118 registrable domains not in Keiyoushi; Aidoku adds 28. Union of all app sources, plus the old Keiyoushi file: **3,111 hostnames / 2,921 registrable domains.**

**Keiyoushi churn:** between the last index before 2026-10-31 and today, 452 hostnames were added and 120 removed. Domains Keiyoushi drops usually still resolve (35 of 40 sampled), so keep a union rather than replacing the file.

**Mirrors are first-class data.** 149 sources carry `mirrorUrls`, e.g. Manganato → `manganato.gg, natomanga.com, nelomanga.net, saiyanmanga.com`; Comick → `comick.live, comick.art` (from `index.json`).

### Fixed extraction

```bash
curl -sf https://raw.githubusercontent.com/keiyoushi/extensions/repo/index.json \
  | jq -r '.extensionList.extensions[].sources[] | (.homeUrl // empty), (.mirrorUrls[]?)' \
  | sed -E 's|^https?://||; s|^www\.||; s|/.*||; s|#$||' \
  | grep -vE '(^localhost|^[0-9.]+)(:[0-9]+)?$|:[0-9]+$' \
  | sort -u
```

### Junk to allowlist

App repos include hosts that are not manga sites or are shared platforms. Found in the union:

- **Generic platforms:** `github.com` (Aidoku), `imgur.com`, `myanimelist.net` (HaruNeko), `archive.org` (Keiyoushi), `deviantart.com`, `pixiv.net`.
- **App sites:** `keiyoushi.github.io`, `mihon.app`.
- **Self-hosted servers:** `127.0.0.1:8096`, `localhost:9999`, `fakkuonion.airdns.org:4096` (Komga/Kavita-style local sources).
- **Shared hosts:** 30+ `*.blogspot.com`, `*.vercel.app`, `*.pages.dev`, `*.workers.dev`, `comic.naver.com`, `page.kakao.com`, `ac.qq.com`. Keep these at host level; never collapse them to the registrable domain. If you use `tldextract`, pass `include_psl_private_domains=True` so `blogspot.com` and `github.io` stay separate. Naver, Kakao and QQ still need host-level entries by hand.

### Official sites are in the app repos too

Keiyoushi ships official-publisher extensions, so the union already contains `webtoons.com`, `mangaplus.shueisha.co.jp`, `viz.com`, `kmanga.kodansha.com`, `kodansha.us`, `tapas.io`, `lezhin.com`, `tappytoon.com`, `manta.net`, `piccoma.com`, `comic-walker.com`, `shonenjumpplus.com`, `manga.bilibili.com`, `globalcomix.com`, and `ridibooks.com`. For a self-control blocker that is probably what you want. If not, filter them out by extension name.

## 2. Existing category lists

| List | Manga category? | Verdict |
|---|---|---|
| UT1 Toulouse ([mirror olbat/ut1-blacklists](https://github.com/olbat/ut1-blacklists/tree/master/blacklists/manga)) | **Yes: `blacklists/manga/domains`**, 652 entries | Includes anime and `crunchyroll.com`; 641 not in app repos; 46/60 sampled still resolve. Last updated 2026-03-15 ([history](https://github.com/olbat/ut1-blacklists/commits/master/blacklists/manga/domains)). Use as a one-time seed. |
| Hagezi Anti-Piracy ([README](https://github.com/hagezi/dns-blocklists#piracy), [file](https://raw.githubusercontent.com/hagezi/dns-blocklists/main/wildcard/anti.piracy-onlydomains.txt)) | No; general piracy, 64,227 entries | Only 23 overlap with the app union (has `mangadex.org`, `comick.io`, `mangapark.net`). Video/torrent-focused. |
| StevenBlack | No; extensions are `fakenews`, `gambling`, `porn`, `social` ([extensions/](https://github.com/StevenBlack/hosts/tree/master/extensions)) | Not useful |
| OISD | No; only big, small, nsfw, nsfw-small ([oisd.nl](https://oisd.nl/)) | Not useful |
| Shallalist | Service shut down Jan 2022 ([pfSense #13107](https://redmine.pfsense.org/issues/13107), [Netgate forum](https://forum.netgate.com/post/1038988)) | Dead |
| Cloudflare Gateway | **"Cartoons & Anime" (76)** and **"Comic Books" (79)** under Entertainment (7) ([domain categories](https://developers.cloudflare.com/cloudflare-one/traffic-policies/domain-categories/)) | Closest commercial category. Coverage of pirate manga sites is unverified; test with your own domains. |
| NextDNS | "Piracy" parental-control category; denylist has no partial wildcards (user reports: [kinox thread](https://help.nextdns.io/t/35yjhv6/frequent-issues-with-rotating-streaming-domains-kinoxkinoz-lack-of-wildcards), [keyword request](https://help.nextdns.io/t/p8yg3xx/feature-request-keyword-based-wildcard-blocking-in-denylist)) | Exact domains only |
| Control D | "Torrents & Piracy" native filter; no anime/manga filter ([filters](https://docs.controld.com/docs/filters)) | Not manga-specific |
| Anifiltrs ([Karmesinrot/Anifiltrs](https://github.com/Karmesinrot/Anifiltrs)) | uBO cosmetic filters for anime/manga sites | Not a domain list |
| awesome-piracy ([Igglybuff](https://github.com/Igglybuff/awesome-piracy)) | — | Archived since 2023 |

### Community indexes

- **FMHY** [`docs/reading.md`](https://raw.githubusercontent.com/fmhy/edit/main/docs/reading.md), "▷ Manga" section: 69 links, 34 not in app repos, but most are noise (`discord.gg`, `reddit.com`, `nyaa.si`). It points to the indexes below.
- **Wotaku** [`docs/websites.md`](https://raw.githubusercontent.com/wotakumoe/wotaku/main/docs/websites.md) "## Manga": 58 hosts, 14 new, and mostly publisher stores (`yenpress.com`, `tokyopop.com`). Its [`docs/.vitepress/mirrors/*.md`](https://github.com/wotakumoe/wotaku/tree/main/docs/.vitepress/mirrors) files list mirror domains per site (e.g. MangaBall → `baetoon.com`, `lgbtoon.com`, `manhwah.com`).
- **The Index** ([Snaacky/theindex](https://github.com/Snaacky/theindex)), **EverythingMoe**, and **JustIndex**: these are web indexes with no public raw domain file found.
- **Verdict:** small yield. Use them for an occasional manual sweep, not automation.

### Scanlation group directories

- **MangaUpdates API:** `POST https://api.mangaupdates.com/v1/groups/search` returns `record.social.site` per group. 100 of 154 hits for "a" had a site field, but many are old Tumblr and Blogspot pages. It needs a search term; an empty one returns 400.
- **MangaDex `GET /group`:** has a `website` attribute. The API was unreachable from this machine during research.

## 3. Discovery by keyword pattern

Measured against [Tranco top-1M](https://tranco-list.eu/) (list `N2V3W`):

| Keyword | Hits | Precision | False positives seen |
|---|---|---|---|
| `manhwa` | 76 | High | none spotted |
| `manhua` | 50 | High | none spotted |
| `webtoon` | 15 | High, but official | `webtoons.com`, `webtoon.com`, `webtoonguide.com` |
| `komik` | 73 | High (Indonesian) | `erokomiksi.com` is porn, still a block |
| `manga` | 656 | Medium | `mangalorean.com`, `greenmangaming.com`, `cepat777semangat…`, `osmangazi…`, `mangaupdates.com` (database, not a reader) |
| `toon` | 397 | Low | `cartoonnetwork.com`, `cartoonbrew.com`, `toonblast.net`, `saskatoon`, `platoon` (80 hits contain `cartoon` alone) |
| `scans` | 95 | Medium | `scansnap.com`, `scansource.com`, `nielsenhomescansurveys.com`, `descansogardens.org` |
| `comic` | 479 | Low | `comicbook.com`, `dccomics.com`, `gocomics.com`, `comic-con.org`, lots of porn-comic sites |
| `raw` | 835 | Unusable | `rawstory.com`, `rawpixel.com`, `mcgraw-hill.com`, `coreldraw.com`, `excalidraw.com` |

**Numbered-mirror families** are the highest-precision pattern. Tranco contains 74 of them: `wfwf\d+` (41), `toonkor\d+` (11), `funbe\d+` (11), `blacktoon\d+` (10), `newtoki\d+`. Keiyoushi's Toonkor source hard-codes the same idea: `Regex("""\d+\.toonkor\.net|toonkor\d+\.org|tkor\d+\.com|\d+\.funbe\.org|funbe\d+\.com""")` ([Toonkor.kt](https://github.com/keiyoushi/extensions-source/blob/main/src/ko/toonkor/src/eu/kanade/tachiyomi/extension/ko/toonkor/Toonkor.kt)).

**Payoff:** 61 of the 101 manga-like entries hand-added to `fullchee-blocklist.txt` are in no app repo, e.g. `frieren-manga.com`, `spyxfamilymanga.org`, `toongod.com`, `mangatoto.net`. Single-series fan sites like these are exactly what keyword rules catch.

### Blocker support

| Blocker | Regex / wildcard | Notes |
|---|---|---|
| Pi-hole | **POSIX ERE regex** on domains, in the deny/allow regex lists; allowlist beats denylist ([docs](https://docs.pi-hole.net/regex/)) | No lookahead, so add false positives as exact allowlist entries. Regex lives in Pi-hole's database, not in gravity adlists. |
| uBlock Origin | `/regex/` network filters; `$document` forces whole-page (strict) blocking; `domain=/regex/` since 1.46.1b17 ([Static filter syntax](https://github.com/gorhill/uBlock/wiki/Static-filter-syntax#document), [Strict blocking](https://github.com/gorhill/uBlock/wiki/Strict-blocking)) | Browser only |
| LeechBlock NG | `*`, `**`, `*+` wildcards ([FAQ](https://www.proginosko.com/leechblock/faq/wildcards/)); "Use regular expression to match blocked URLs" (`regexpBlock`) and **page-content keywords** (`~keyword`, optionally title-only) ([options.html](https://github.com/proginosko/LeechBlockNG/blob/master/options.html)) | Content keywords block unknown sites with no domain list at all |
| NextDNS | Denylist covers subdomains; no `*kinox*`-style partial wildcards (community reports above) | Exact list only |
| `/etc/hosts` | None | Exact list only |

**Suggested rules** (Pi-hole ERE; adapt for uBO and LeechBlock):

```
(^|\.)[^.]*(manhwa|manhua|komik)[^.]*\.[a-z.]+$
(^|\.)[^.]*manga[^.]*\.[a-z.]+$
(^|\.)(toonkor|tkor|newtoki|manatoki|booktoki|blacktoon|wfwf|funbe)[0-9]+\.
(^|\.)[0-9]+\.(toonkor|funbe)\.
(^|\.)[^.]*(scans|scan|toon|webtoon)[^.]*\.(to|io|net|org|com|xyz|site|online|me|cc|gg|lat|my)$
```

For the `manga` rule, allowlist `mangalorean.com`, `greenmangaming.com` and `mangaupdates.com`, plus any `*semangat*` or `*osmangazi*` you hit. Keep `toon`, `scan` and `comic` out of regex unless you accept `cartoonnetwork.com`-type hits. Use them only for the review queue.

## 4. Certificate Transparency and new-domain feeds

- **crt.sh cannot do infix keyword search.** `?q=%25manhwa%25.com` returns 502, and `manhwa%25.com` returns "Unsupported use of '%'". `?identity=%25manhwa%25` matches only certificate tokens equal to "manhwa" (8 results, 0 manga readers). crt.sh is still useful for one known domain: `?q=%25.asurascans.com` returns 124 certs, listing subdomains.
- **Streaming CT for keywords:** run [certstream-server-go](https://github.com/d-Rickyy-b/certstream-server-go) (maintained, drop-in for CaliDog's) and filter `all_domains` by the keyword rules. CaliDog's own [certstream-python](https://github.com/CaliDog/certstream-python) was last pushed 2024-07.
- **WhoisDS free NRD feed:** a daily zip at `https://www.whoisds.com/whois-database/newly-registered-domains/<base64("YYYY-MM-DD.zip")>/nrd`. 2026-11-28 had 70,000 domains; 65 matched `manga|manhwa|manhua|webtoon|komik`. Real hits included `mavenmangaverse.com`, `mangarare.com` and `3dmanhua.vip`, plus Chinese `*manhua*.cn` spam and false positives `osmangaziescortdort.xyz` and `kidscan.de`.
- **Shreshta NRD** ([repo](https://github.com/shreshta-labs/newly-registered-domains)): only a 10,000-domain daily sample. Low value.
- **Legit sites the keywords would hit:** `webtoons.com`/`webtoon.com` (Naver), `mangaplus.shueisha.co.jp`, `kmanga.kodansha.com`, `mangaplus-creators.jp`, `mangaupdates.com`, `comic-walker.com`, `kuaikanmanhua.com`, `manga.bilibili.com`. `viz.com` and `kodansha.us` contain no keyword. For a self-blocker, most of these are wanted blocks. Allowlist only databases you still want, e.g. `mangaupdates.com` or `anilist.co`.
- **Treat CT/NRD hits as candidates.** Brand-new domains are often parked. Auto-add only `manhwa|manhua|komik` and the numbered-mirror patterns; queue `manga` for review.

## 5. Domain hopping

- **Toonkor/Funbe:** "move to a new domain every few days, and their old domains redirect to it". The extension follows the redirect at runtime instead of hard-coding the domain ([Toonkor.kt](https://github.com/keiyoushi/extensions-source/blob/main/src/ko/toonkor/src/eu/kanade/tachiyomi/extension/ko/toonkor/Toonkor.kt)). Core added "keep the picked mirror when its domain moves" on 2026-11-24 ([#21386](https://github.com/keiyoushi/extensions-source/commit/7e256e0158)).
- **Mangakakalot/Manganato (MangaBox):** domain updates in [#7781](https://github.com/keiyoushi/extensions-source/commit/f0a78dcc46) (2025-03) and [#20312](https://github.com/keiyoushi/extensions-source/commit/e2cf771063) (2026-10). The current mirror set is `manganato.gg`, `natomanga.com`, `nelomanga.net`, `saiyanmanga.com`, `mangakakalove.com` and `katamanga.com`.
- **Bato:** mirrors updated in [#6748](https://github.com/keiyoushi/extensions-source/commit/09cabc92b4). Only `bato1.co.uk` ("Bbato") remains in today's index; `bato.to` is in no app list, so add it by hand.
- **Asura:** official `asurascans.com`, plus "unoriginal" clones `asuratoons.info` and `comicasura.net` (index.json). Your manual list also has `asuracomic.net`, `asurascans.ro` and `asuratoon.co.in`.
- **Reaper:** moved site in [#4359](https://github.com/keiyoushi/extensions-source/commit/925a2b8897) (2024-08).
- **Comick:** the original was removed in "Remove dead sources" [#21397](https://github.com/keiyoushi/extensions-source/commit/8414185894) (2026-11-24); "Comick (Unoriginal)" now points to `comick.live` and `comick.art`.
- **How to keep up:**
  - Follow redirects from every known domain weekly. 7 of 40 sampled dropped Keiyoushi domains redirected to a new host (`manga-spark.net → sparkmanga.net`, `yakshascans.com → ravenscans.org`, `newcat1.xyz → cattoons.org`, `komikindo4.link → komikindo.click`, `catzaa.com → catzaa.net`).
  - Never delete old domains.
  - Re-pull the app repos daily; their maintainers fix domains within days because the apps break otherwise.

## Recommended pipeline

| Step | Source | Cadence | Adds |
|---|---|---|---|
| 1 | Keiyoushi `index.json` (homeUrl + mirrorUrls) | Daily | ~1,870 |
| 2 | Aidoku `index.min.json` (baseURL) | Daily | ~30 new |
| 3 | HaruNeko source regex | Weekly | ~120 new |
| 4 | Kotatsu parsers (Gekkoushi or a live fork) source regex | Monthly or one-off | ~830 new |
| 5 | UT1 `manga/domains` | One-off seed (optional) | ~640 |
| 6 | Redirect follow on the whole list, add final hosts | Weekly | tens |
| 7 | Tranco top-1M keyword scan (high-precision patterns auto, others reviewed) | Weekly | ~570 first run |
| 8 | WhoisDS NRD (or certstream) keyword scan → review file | Daily | ~5–20 real/day |
| 9 | Subtract allowlist (generic platforms, app sites, localhost/IP:port) | Every build | — |
| 10 | Union with previous output; never drop | Every build | — |

- **Expected size:** ~3,700 exact hostnames from steps 1–4 and 7, or ~4,300 with UT1. Growth runs a few hundred per month (Keiyoushi alone net +330 in Nov 2026).
- **Regex layer:** apply the rules from section 3 in Pi-hole, uBO (`$document`) and LeechBlock (`regexpBlock`). `/etc/hosts` and NextDNS only get the exact list.
- **Run it in CI:** a GitHub Actions cron in `Fullchee/domain-blocklist`. The repo has no CI today; refreshes run through `just ci` and a pre-commit hook ([Justfile](https://github.com/Fullchee/domain-blocklist/blob/main/Justfile), [README](https://github.com/Fullchee/domain-blocklist/blob/main/README.md)).

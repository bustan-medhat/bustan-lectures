# Bustan lectures index v2: file/format spec (static JSON, UTF-8, minified)

Generated 2026-12-02. Root: /downloads/lectures-index-v2/ (6,276 files, 128 MB raw, ~38.5 MB gzip). No audio is stored; only metadata + links.

## Files
- manifest.json  {v:2, generated, audio_base_fq, ih_url_prefix, sheikhs:[Sheikh]}   (333 sheikhs, sorted by ec desc)
  Sheikh = {id, name, src:[ 'ih'|'ia'|'rss'|'fq' ], sc: series count, ec: episode count (all sources, may overlap),
            fq_n: faqieh items, fq_aud: faqieh items with hosted audio, hours: approx total hours, ver: 8-char hash of series list}
- sheikh/<id>.json  {id, name, series:[Series]}                  (3.2 MB raw / 0.6 MB gz for all 333 files together)
  Series = {id, t: title, src, g: 'ih'|'ia'|'rss'|'fq', n: episodes, sec: total seconds, aud?: (fq only) episodes with hosted audio,
            base?: URL prefix (ih/ia/rss only), mb?: size MB (ih/ia/rss), tp?: topic (ih only)}
- eps/<id>.json     {<seriesId>: {src, e:[Episode]}}  episodes grouped by series.
  If the file is {split:true, series:[ids]} (18 big sheikhs) the episodes of a series are in eps/<id>/<seriesId>.json as {src,e:[...]}.
- recent.json       {v:2, generated, items:[[sheikhId, seriesId, faqiehMediaId, title, sec, pubDate, refs]]}  items published in last 14 days (2,832 now).

## Episode tuples (depends on series.g)
- g = 'ih' | 'ia' | 'rss' (from v1):  [n, title, sec, bytes, ref]
  URL = series.base + ref.  For 'ih' the base starts with "ih:" -> replace "ih:" with manifest.ih_url_prefix (https://d1.islamhouse.com/data/). 'ia' base is https://archive.org/download/<id>/ and ref is URL-encoded file name. 'rss' base is an anchor.fm play prefix or a full URL in ref (see v1 gen.py feed()).
- g = 'fq' (faqieh):    [n, title, sec, pubDate(YYYY-MM-DD), refs[]]
  refs in priority order:  "f:<id>" = hosted audio, URL = manifest.audio_base_fq + <id>  (direct, audio/webm Opus ~31 kbps, Range works, no referer needed; verified 33/33 samples)
                           "y:<videoId>" = YouTube video id. NOT audio-sized by itself: only for the optional remotely switchable extractor path. Show as 'YouTube only' badge when no "f:" ref.
  Episode numbers n are by publication date ascending within the series.
  Faqieh series ids: 'fqp<playlistId>' for real playlists; 'fqy<speakerId>_<year>' for uncategorised items of that year. An item that is in several playlists appears only in its first playlist.

## Playback resolver contract (for the app; not implemented here)
Resolve(episode) -> ordered list of sources: direct audio first (ih/ia/rss URL or f:), then optional y: via the extractor (feature flag from remote config; default OFF until the user turns it on).

## Update
recent.json + manifest.ver per sheikh tell the app what changed: re-download sheikh/<id>.json when ver differs. New faqieh items usually appear first with only a "y:" ref; the hosted "f:" ref appears later (lag not measured), so the sync must re-check items from the last 30 days.

## Known limits
- Sheikh names merged heuristically across sources (not human-reviewed); the same lecture can appear in two sources (no cross-source dedupe).
- Only sheikhs with >=20 lectures in their best single source are included (333); 96 smaller names dropped.
- Faqieh counts exact (full crawl 2026-12-02): 657,440 items / 335,740 with hosted audio across all 209 speakers; 652,108 / 332,688 inside this index (speakers below the threshold were left out).
- Sizes: bundle option A (manifest + sheikh/*.json only): ~0.6 MB gz, lazy-load eps from remote or cache; option B (everything): ~38.5 MB gz.

## Additions (round 3, 2026-12-02)
- 3 sheikhs flagged "new":true in manifest (ids nw_ayman, nw_yasser, nw_hosny); manifest now has 336 sheikhs.
- New series g values: 'yt' = YouTube-only series, episode tuple [n,title,sec,'',["y:<videoId>"]] (no audio-sized source); 'sc' = SoundCloud, tuple [n,title,sec,date,["s:<permalink>"]] (resolve a stream through the SoundCloud API; fragile, optional).
- g='rss' may have base '' and then the 5th tuple field is a full enclosure URL (direct audio).
- Yasser's SoundCloud RSS feed is empty; tracks (132) came from the SoundCloud public API.

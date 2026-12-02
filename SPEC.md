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

## Update 2 (2026-12-02, late)
- Series field `grp` (optional, fq series only): normalized title stem shared by >=2 series of the same sheikh (seasons of one programme, e.g. "فضفضة الأحد" per year). UI: group series with equal `grp` under one course heading, ordered by series title. Year buckets "fqy<id>_<year>" share grp "مواد غير مصنّفة". 1,813 series have grp.
- Series g='x' = extra direct-audio series merged from SoundCloud / RSS (src 'soundcloud' or 'rss'). Episode tuple [n,title,sec,date,[ref]] where ref is "s:<soundcloud permalink url>" (resolve via SoundCloud API; unofficial, usually HLS aac) or "u:<direct audio url>" (RSS enclosure; plain HTTP GET, Range ok).
- fq episodes may now carry "s:"/"u:" refs placed BEFORE "f:" and "y:" (matched duplicates by title+duration). Priority: u: > s: > f: > y:.
- manifest sheikh entries: `src` may contain 'x'; `new:true` marks sheikhs added from outside the original census.
- REMOVED.json lists non-religious items removed from faqieh data (3 items).
- Known: unmatched duplicates between faqieh and SoundCloud remain when titles differ.

## Update 3 (2026-12-02, night)
- 12 YouTube-only sheikhs added (ids `yt_<key>`, manifest `src:['yt']`, `new:true`, extra field `yt_channel` = channel id): عبدالله كامل، محمد الحسن الددو، وديع اليمني، محمد رسلان، محمود المصري، فراج الصهيبي، منير قمنطر، محمد مزيان، أبو عبد الرحمن المتوكل، زين خير الله، مصطفى الهلالي، محمود الحسنات. Only official channels (channel title says official) with >=100K subscribers. Series: one per YouTube playlist (g='yt', first-playlist-wins) + one "مواد غير مصنّفة" series. Episode tuple [n,title,sec,'',["y:<videoId>"]]. NO audio-sized source: show the 'YouTube only' badge; playback only through the optional extractor. The `hours` of وديع اليمني (18,712) is inflated by multi-day live streams.
- أحمد العزب (x6e81d4) and أحمد العربي (fq164) got extra g='yt' series from their official channels (UCAhQ6OE0QwGmoIKdQFwTn2w; UCF3kYy_SVFZVj5-YbFriKpQ, UCoGV-Z35zpBM-FRLTX0Ydhg, and a fan re-upload channel UCDfzin0AxCnf1-GNXtklaUw).
- Counts: manifest now 348 sheikhs.
- Update 3b: optional internal series field `ev` (evidence level, NOT for display: 'title-match' = YouTube items kept only because the title contains the sheikh's name; 'name' = SoundCloud account name match). The UI must not show official/unofficial labels. nw_ayman got YouTube series from other channels carrying his lectures plus 3 SoundCloud accounts (g='sc', refs "s:<permalink>").

## Update 4 (2026-12-03, 00:20)
- SoundCloud pass for the 9 sheikhs of the YouTube pipeline: سمير مصطفى (fq25), أمجد سمير (fq149), أحمد العزب (x6e81d4), محمد الغليظ (fq15), محمد حسان (hassan), محمد العريفي (arifi), عائض القرني (qarni), الشعراوي (shaarawy), عبد الحميد كشك (kishk).
- All SoundCloud series now use g='x' with the episode tuple [n,title,sec,date,["s:<permalink>"]]; the earlier g='sc' code used for nw_ayman is retired and rewritten to 'x'. Series field ev='name' means matched by account name only (never displayed).
- Top-ups on already-merged accounts, deduped by permalink: fq25 848 to 1089 tracks, fq149 961 to 1058, fq15 922 to 1997.
- New accounts: hassan 854 tracks (account: الشيخ الدكتور محمد حسان), arifi 29, qarni 128, shaarawy 134 + 1198 (the second account filtered to drop 50 tracks whose titles name other reciters), x6e81d4 7.
- Rejected, not merged: the account named الشيخ كشك (1118 tracks, mostly الحصري / بدر التركي recitations, only 26 mention كشك); the accounts named مريم الشعراوي (a different person, a reciter); generic Mohamed Hassan accounts.
- Items after the pass: fq25 6,072 / fq149 3,121 / x6e81d4 2,013 / fq15 6,128 / hassan 14,567 / arifi 10,604 / qarni 7,409 / shaarawy 22,587 / kishk 11,217 (unchanged).

## Update 5 (2026-12-03, 00:40)
- Same YouTube title-match pipeline applied to 6 more sheikhs (the user's «وغيرهم»): محمد صالح المنجد (munajjid), أبو إسحاق الحويني (howeny), أحمد النقيب (fq129), أحمد جلال (fq118), مصطفى حسني (nw_hosny), ياسر ممدوح (nw_yasser).
- Counts: munajjid 24,073 to 24,448 (+375, 4 series); howeny 12,207 to 13,289 (+1,082, 3 series); fq129 11,369 to 11,446 (+77, 3); fq118 4,840 to 5,258 (+418, 5); nw_hosny 1,117 to 3,010 (+1,893, 4); nw_yasser 753 to 814 (+61, 3).
- Two filters added for these passes, and they should be used on every later pass:
  1. Non-Arabic titles are dropped (no Arabic character in the title). They are mostly machine-translated dubs of the same lecture (e.g. Soul Media's English uploads of مصطفى حسني). Dropped: 33 for fq118, 297 for nw_hosny, 21 for nw_yasser.
  2. Title dedupe against the sheikh's existing episodes, on a normalized 40-character stem (diacritics and punctuation removed, lowercased). This catches duplicates that videoId dedupe cannot see when the existing copy came from RSS or archive.org with no y: ref.
- Channels whose upload list exceeds 9,000 videos are skipped rather than fetched (their content normally already arrives through faqieh): the official channels of المنجد (10,263), الحويني was 4,538 and fully covered (3,851 title matches, 0 new), النقيب (9,780), أحمد جلال (4,276, 3,525 matches, only 8 new), مصطفى حسني (11,743), قناة الرحمة and قناة الندى (20,000+).
- Measured title-duplication of the YouTube additions against each sheikh's existing episodes (all 11 sheikhs of the two passes): 0 to 3 percent, except كشك at 10 percent (600 of 6,106). No bulk duplication was found.

## Update 6 (2026-12-03, 00:40): rollback of the non-scoped passes
- The user restricted the YouTube/SoundCloud expansion to six sheikhs only: سمير مصطفى (fq25), أمجد سمير (fq149), أحمد العزب (x6e81d4), أحمد العربي (fq164), محمد الغليظ (fq15), أيمن عبد الرحيم (nw_ayman).
- Every series added today for any other sheikh was removed by restoring that sheikh's files to their state before the pass: محمد حسان, محمد العريفي, عائض القرني, الشعراوي, كشك, المنجد, الحويني, أحمد النقيب, أحمد جلال, مصطفى حسني, ياسر ممدوح. 33,766 items removed in total. The 12 YouTube-only sheikhs (yt_*) are unchanged.
- Their pre-removal state is still in git history (commit d2eb394); the rollback commit is af02e44.
- Index now: 348 sheikhs / 838,156 items.
- Update 4 and Update 5 describe methods and measurements from those passes; their per-sheikh counts no longer apply except for the six.
- أحمد العربي (fq164) gained one SoundCloud series (xs_sc_arabi, 15 items: فاهم podcast episodes, khutbas, other podcast appearances), filtered to drop recitations, a music track and duplicates.

## Update 7 (2026-12-03, 01:20): non-Arabic titles removed from the six
- The user asked to drop the non-Arabic-titled items added for the six sheikhs. 527 items removed, only inside series carrying the internal `ev` field (the series added by the YouTube/SoundCloud passes): سمير مصطفى 2, أمجد سمير 477, أحمد العزب 5, محمد الغليظ 1, أحمد العربي 0, أيمن عبد الرحيم 42.
- Counts after: fq25 6,070 / fq149 2,644 / x6e81d4 2,008 / fq15 6,127 / fq164 775 / nw_ayman 1,255. Index: 348 sheikhs / 837,629 items.
- Episode numbering inside the affected series was renumbered 1..n; series `n`, `sec` and the manifest `hours` were recomputed. Nothing outside the six was touched.
- The pre-filter state is in git (commit c1bcdb3) and in the tarball the task agent kept; the filter commit is the one that follows.

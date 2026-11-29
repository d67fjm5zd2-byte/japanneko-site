# 猫の目の色 front-run — 29 Nov 2026

Antoine asked to push on organic traffic/ranking for the queries already surfacing in Search
Console. Baseline this rests on (29 Nov Search Console check, Performance report, last 28 days):

- 313 impressions / 9 clicks / 2.9% avg CTR / 22.4 avg position (up from 250 impressions on 28 Nov)
- Japan 259 of 313 impressions (83%), consistent with the 87%-Japan shift first seen 28 Nov
- `猫 目の色` query: matched only a thin zatsugaku recap page (no FAQ, no sources, no comparison
  table), ranking position ~40

Because this was a confirmed direct query match sitting on live impressions with no real article
behind it, it was front-run today instead of waiting for its scheduled 1 Mar slot in
`site/topics.md`. Published as `/blog/neko-me-no-iro/` (猫の目の色の種類と意味：オッドアイが起こる理由):
5 color types with a comparison table, kitten eye-color-change timing, odd-eye genetics, and the
white-cat/blue-eye/hearing link (citing a 2019 UK study and a conflicting 2022 Poland study), with
5 cited sources and a vet-referral note. 3 credited library photos (blueeye02/blueeye10/greeneye09),
none reused from another post.

A second gap found in the same check — `猫の祖先` (cat ancestry/origin), 7 impressions at position
24, zero existing coverage — was queued as a new topic (31 May slot) rather than written today,
since it needs its own research pass rather than reuse of this session's sourcing.

Also picked up incidentally on this rebuild: a second instance of the zatsugaku slug-collision bug
(see PR #24) — a new `261128_CAR_nakigoe` carousel (7 photos, `production/nov28/`) reused the
`/zatsugaku/nakigoe/` slug of an older Oct 26 carousel. The existing dedup fix in `load_zatsugaku()`
(keeps the newest-dated post per slug) already resolved it correctly; this rebuild just carries that
resolution into the repo.

See `docs/blog-topics-search-console-28nov.md` for the fuller topic-queue reasoning from 28 Nov.

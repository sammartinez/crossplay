# MR-016 (small) · PLAN-005 test-helper follow-ups

Source: Principal second-pass review of MR-015 (`.team/mrs/MR-015/principal-review-1.md`), listed under "Follow-ups" in `.team/plans/PLAN-005.md`.

Test-only change. No change to `src/`, fixtures, `package.json`/lockfile, or what the repo-level checks (layout, deploy, pageShell, literals, purity) assert. No assertion changes in meaning; test count stays 760 (or the same set of behaviors is still asserted).

1. **`mockSpotifyCase` signature** (`tests/support/cases.ts`): its `itunes` parameter is `JsonpOutcome | ((src) => JsonpOutcome)` and branches on `typeof`; its siblings (`mockAppleCase`, `mockReportedCase`) take a plain `JsonpOutcome`. Give the four case helpers one consistent shape (e.g. a single type for `itunes`, or an options object if that reads better), and update callers (e.g. `api.test.ts` currently calls `mockSpotifyCase(SPOTIFY_TRACK.link, undefined, 'error')`).
2. **Shared Spotify-track / Apple-track result data**: move the values still written out per file into `tests/support/cases.ts` as literals (not imported from `src/constants.ts`): Spotify-track title, oEmbed thumbnail, candidates (Queen/Petersens); Apple-track art and search terms. Use them in `tests/App.test.tsx`, `tests/lib/api.test.ts`, `tests/lib/lookup.test.ts` (and any other file holding a copy, e.g. `SPOTIFY_TRACK_CONVERSION`).
3. **`APPLE_TRACK.link`**: replace the written-out Apple track link in `tests/lib/api.test.ts` (Apple-track whole-result `toEqual`) and `tests/lib/share.test.ts` (`links.apple`). Keep expected share-text literals written out.

Red-before-green: not applicable (test-only refactor; suite green before and after), as with PLAN-005 T3.
Gates: `npm test`, `npm run lint`, `npm run typecheck`.

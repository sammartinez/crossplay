---
mr: MR-016
round: 1
reviewer: sr-engineer
verdict: approved
blocking: 0
nits: 1
red_before_green: confirmed
---

## Summary
All three follow-ups (MR-015 principal N1–N3) are done. The Apple, Spotify and Reported case helpers now take one options object, and `itunes` is a plain `JsonpOutcome` in all three. The Spotify-track and Apple-track result values are defined once, as literals in `tests/support/cases.ts`. `APPLE_TRACK.link` replaces the written-out link in the `api.test.ts` whole-result `toEqual` and in `share.test.ts` `links.apple`, and the expected share text is still written out. I checked every changed assertion against its old literal: every value is identical, including `{ apple: APPLE_TRACK.link, ...APPLE_TRACK_SEARCHES }` against the old `links` object, `APPLE_LINKS` in `App.test.tsx`, and the candidates in both `toEqual`s. The mock defaults still run per call, and no caller passed a function as `itunes`, so moving the default-by-entity branch from `typeof` to `undefined` keeps behaviour the same. No assertion was weakened, removed or added. Red-before-green does not apply to a test-only refactor; `gates.md` records 760/760 before and after, and lint and typecheck are clean. No `src/`, fixture or package changes appear in `diff.patch`.

## Comments

### N1 · nit · [TEST] · tests/support/cases.ts:48
The Queen candidate's `url` writes out the same string as `APPLE_TRACK.link` (cases.ts:29), twenty lines above in the same file. N3 asked for `APPLE_TRACK.link` wherever the Apple track link is written out, so `url: APPLE_TRACK.link` would match.

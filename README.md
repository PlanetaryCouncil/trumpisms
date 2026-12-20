# The Trumpisms Register

A running ledger of renamings, annexations and acquisitions, each scored on three axes.
Single self-contained page: `index.html` (data lives in the `ENTRIES` array in the inline script).

Published as a Claude artifact (maintainer access only):
https://claude.ai/artifact/Uouv5q92uWnFmwWtpd3XTb

Discussion and re-scoring: https://t.me/planetarycouncil

## Adding an entry

```js
{
  id: "012",                 // file number, zero-padded
  date: "2026-09-01",        // ISO; drives the "Newest" sort
  status: "signed",          // signed | built | executed | stated | floated | observed | unverified
  title: "…",
  desc: "…",                 // what happened, 2–3 sentences
  note: "…",                 // the mono footnote: the catch, the precedent, the veto point
  src: [{ label: "…", url: "https://…" }],  // optional; renders as ↗ links under the note
  shot: { file: "shots/NNN-slug.webp", w: 1170, h: 1502,   // optional; the original post as captured
          alt: "…", caption: "…" },                      // image lives in shots/, links to full size
  embed: [{ kind: "youtube" | "x" | "truth", id: "…", caption: "…", h: 440 }],
                             // optional; the original video or post, playing in place.
                             // id = YouTube video id / X status id / Truth Social post id.
                             // h overrides the frame height for a short or long post.
  serious: 0,                // 0 = riff at a rally,        10 = signed, staffed, funded
  satire:  0,                // 0 = ordinary politics,      10 = indistinguishable from parody
  undo:    0                 // 0 = reversed by memo,       10 = irreversible
}
```

When the maintainer supplies an original — a video, a post, a screenshot — it goes on the entry itself (`embed` / `shot`), not only in `src`. The point of the register is the evidence in front of you.

`signed`/`built`/`executed` group under the "Acted on" filter; `stated`/`floated` under
"Said aloud"; `observed`/`unverified` under "Just him".

Omit an axis entirely (rather than scoring it 0) when it has nothing to measure — it renders
as a dashed "—" meter and sorts to the bottom of that axis. A zero is a judgement, a dash is
an admission.

The three scores are AI-assigned, single-pass, and the page says so. Re-scoring happens in the
Telegram channel: https://t.me/planetarycouncil

Republish after editing by pointing the Artifact tool at `index.html` with the URL above.

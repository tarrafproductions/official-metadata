# Lyrics

## Identity and filenames

Lyrics use the existing canonical recording identifier from
[`releases/live-tracklists.jsonld`](../releases/live-tracklists.jsonld) and
[`releases/studio-singles.jsonld`](../releases/studio-singles.jsonld).
The filename is the fragment of that recording's `@id` followed by `.txt`.
For example, `https://aliktarraf.com/#tarraf-productions-live-vol-ii-track-03`
resolves to `lyrics/tarraf-productions-live-vol-ii-track-03.txt`, and
`https://aliktarraf.com/#catalog-trk-0046` (SWINGS, SNG-001) resolves to
`lyrics/catalog-trk-0046.txt`.

Use the canonical recording ID to join lyrics to a recording. Album track
positions repeat across volumes. Keep the existing recording IDs, ISRCs, album
identities and SNG identifiers. The canonical track list remains the only
recording and order register. Vol. III track 4, Still Yours, is the existing
recording `catalog-trk-0260` (also single SNG-215); it has one file,
`lyrics/catalog-trk-0260.txt`, referenced from both import files.

## Current coverage

| Set | Import file | Covered | Total |
| --- | --- | ---: | ---: |
| Tarraf Productions Live, Vol. I: The Opening | `vol-i-lyrics.json` | 22 | 22 |
| Tarraf Productions Live, Vol. II: The Fire | `vol-ii-lyrics.json` | 23 | 23 |
| Tarraf Productions Live, Vol. III: The Encore | `vol-iii-lyrics.json` | 19 | 19 |
| Studio singles SNG-001 – SNG-275 | `studio-singles-lyrics.json` | 275 | 275 |

All 338 recordings have a file (338 TXT files). Fifteen of them are
instrumental annotations with contentType `instrumental_annotation`:
Vol. I track 14 (`[Instrumental with Non-Lyrical Vocals]`, owner-supplied) and,
as `[Instrumental]`, confirmed by the owner on 2026-11-13: Vol. II track 5
Arabica Overture; Vol. III track 10 OBARABO BODY RITUALS and track 15 Aureum
Orchestra; singles IBIZA FESTIVAL, DESTINATION, LOST, DistroKid, Instagram,
Spotify, LIFE RACING, NON STOP, EPIC MODE, Разлом and ObaTar.

## Source and import

The owner supplied `aliktarraf-lyrics-all.zip` on 2026-11-13. The export
provenance below is documented in that supplied package. Import checks were
performed against the canonical repository snapshot
`a95e52572f8fea29a5074ae73815111573e3099a`.


Vol. I is unchanged: owner-supplied `Vol I.rtf` of 2026-10-26 (see commit
a95e52572f8fea29a5074ae73815111573e3099a).

Vol. II, Vol. III and the singles were exported read-only on 2026-11-13 from
the lyrics fields of the owner's DistroKid release pages (278 releases,
339 track rows). Every DistroKid track was joined to a recording by ISRC only
(uppercase, hyphens and spaces removed); all 339 rows matched one of the 338
repository recordings, and every repository recording had a DistroKid row.
No title or order matching was used.

Export file SHA-256: `d580edd9a9ee2fd3ace00577d46d6b57189f422a3b9a6c8d47382d8161f05f10`.

The two covers have empty DistroKid lyrics fields; their texts were supplied by
the owner on 2026-11-13 and are kept verbatim, including sung repetitions such
as "you you need" and "I I will": SNG-231 I Will Always Love You
(`catalog-trk-0276`) and SNG-234 Coco Jamboo (`catalog-trk-0279`).

Normalization applied to every DistroKid text: CRLF to LF; invisible LRM/RLM
marks (U+200E/U+200F) removed at line starts and ends (the approved Vol. I
files contain none); trailing whitespace trimmed; runs of spaces inside a line
reduced to one; runs of more than one empty line reduced to one; no leading or
trailing empty lines; a single final LF. Owner-supplied cover texts were only
trimmed of trailing spaces and given a single final LF.

DistroKid stores the store-formatted version of the text. Compared with the
Vol. I owner files, it has no section or speaker labels, almost no
punctuation and longer joined lines; on Vol. I the words agree at
95–100 % for 20 of 21 texted tracks. Vol. II, Vol. III and most singles
therefore look plainer than Vol. I until richer owner files are supplied.

## Editorial corrections

On 2026-11-13, on the owner's instruction, right-to-left display artifacts
from DistroKid were corrected. All imported texts were scanned for invisible
marks inside a line, a lower-case line ending in a capitalised word that
belongs to the next line, glued Arabic words and similar displacement. Clear
cases fixed:

- `catalog-trk-0237`, Bèsame, Ya habibi:
  `No te apartes⟨RLM⟩Quédate aquí` → `No te apartes` / `Quédate aquí`;
  `يا حبيبتييا نوري` → `يا حبيبتي` / `يا نوري`;
  `يا حبيبيلا ترحل` → `يا حبيبي` / `لا ترحل`.
- `catalog-trk-0277`, Aliana:
  `We are family⟨RLM⟩Family` → `We are family` / `Family`;
  `يا شمس يا شمسقومي قومي` → `يا شمس يا شمس` / `قومي قومي`;
  `мир не всегда добрей ⟨RLM⟩Пусть` → `Пусть мир не всегда добрей`;
  `делах ⟨RLM⟩В` → `В делах`.

Split lines follow the short-line structure of the neighbouring lines. No
accidental duplicate paste was removed in this batch. `catalog-trk-0083`,
PARADOX, consists of two identical halves; the owner confirmed the repetition
is intentional (techno club track) and it is kept.

## Source details awaiting review

- Vol. I track 18, I Rise: the supplied `[?]` under Lezzy and the explicit
  `[Restart]` are retained. The final supplied line is `Every scar is a story`;
  unresolved words have not been invented.

- DistroKid titles differ from the catalog for `catalog-trk-0278`
  (DistroKid «ОБРАТНЫЙ ОСЧЁТ», catalog «ОБРАТНЫЙ ОТСЧЁТ») and
  `catalog-trk-0087` (DistroKid «R (Воздушный Шар)», catalog «Воздушный Шар»).
  The catalog title is used.
- `catalog-trk-0237`, Bèsame, Ya habibi: line 3 reads `Oto танцуй ya habibi`
  as stored in DistroKid; not changed.

## Package validation on 2026-11-13

All 339 supplied appearances match the canonical recording IDs and ISRCs;
all live album positions and single release IDs match the canonical graphs.
They reference 338 unique TXT files. All 22 existing Vol. I texts are byte-for-
byte unchanged, including the corrected single copy of Добро и Зло.
The four handoff JSON files agree exactly with their referenced TXT bytes.
They are generated delivery views in the supplied ZIP; this repository keeps
the canonical graphs and one TXT source per recording, without a second
manually maintained catalog or recording mapping table.

Still Yours has the canonical album display name `Still Yours` and canonical
recording name `Still Yours (LIVE)`. Both appearances use recording
`catalog-trk-0260` and identical text. This is an intentional shared recording.

Fifteen unique files contain instrumental annotations. PARADOX's exact whole-
text repetition is documented as intentional in the supplied package and is
retained. No other exact whole-text double paste was found.

Source ZIP SHA-256: `abf9eda66c63235903bf627d4661f529246f1129d4e797ea795cbbf75190f6ab`.

## Website integration

Import lyrics at build time from the same reviewed, pinned repository
snapshot as the catalog. For a recording, extract the fragment of its `@id`
and read `lyrics/<fragment>.txt` only when that file exists. Missing files
mean text has not been supplied; do not substitute another recording's text.
Render text with preserved line breaks and suitable Arabic directionality.

Adding files to this repository does not deploy the website or establish
that the words have been checked against the audio recording.

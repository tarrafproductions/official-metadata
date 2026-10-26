# Live lyrics

## Identity and filenames

Live lyrics use the existing canonical recording identifier from
[`releases/live-tracklists.jsonld`](../releases/live-tracklists.jsonld).
The filename is the fragment of that recording's `@id` followed by `.txt`.
For example, `https://aliktarraf.com/#tarraf-productions-live-vol-i-track-03`
resolves to `lyrics/tarraf-productions-live-vol-i-track-03.txt`.

Use the canonical recording ID to join lyrics to a recording. Album track
positions repeat across volumes. Keep the existing recording IDs, ISRCs, album
identities and SNG identifiers. The canonical track list remains the only
recording and order register.

## Current coverage

All 22 positions of **Tarraf Productions Live, Vol. I: The Opening** have
owner-supplied text files, including spoken introductions, instrumental
annotations and the closing drum solo. Vol. II and Vol. III are pending import.

## Source and import

The owner supplied `Vol I.rtf` on 2026-10-26 with 22 blocks separated by lines
of equals signs, explicitly in album order. Each block was checked against
the canonical ListItem position and its title-specific content before the
existing recording ID was used as its filename.

Source file SHA-256: `f678a387a27ac880df0b20b7f2f6f5e2a7039b79dff42f96ea0d82979f2dd927`.

This RTF supersedes the earlier screenshot transcription of Abu Dhabi Nights.
Its opening Arabic line is now taken directly from the owner-supplied file.
No live Genius page was used to retrieve this batch.

UTF-8 extraction was independently compared using LibreOffice and Pandoc.
The RTF uses Arabic font character set 178 for 35 escaped bytes; those bytes
were decoded as Windows 1256 for the independent comparison. Both decoders
then agreed on every non-whitespace character in the complete source.
Unicode line separators were converted to LF and excessive empty lines were
normalized. Words, punctuation, diacritics, speaker labels, sung repetitions
and live speeches were preserved during the initial import. All 22 files
passed non-whitespace character preservation, UTF-8 round-trip, unique filename
and bracket checks at that stage. The subsequent accidental-paste correction
is documented below.

## Editorial corrections

On 2026-10-26, following the owner's correction instruction, the second
identical complete copy of track 19, Добро и Зло, was removed as an accidental
paste. The retained complete copy, its internal choruses and wording are
unchanged. All 22 Vol. I texts were scanned; no other exact whole-text duplicate
was found.

Correct obvious typographical errors and accidental duplicate pastes before
publication, and record substantive corrections here. Preserve intentional sung
repetitions, live restarts and stage dialogue. An unresolved passage such as
`[?]` requires evidence; do not invent words.

## Source details awaiting review

- Track 18, I Rise: the source contains `[?]` under Lezzy and an explicit
  `[Restart]`. Both are preserved. The unresolved passage has not been guessed.
  The block ends with `Every scar is a story`; no ending was added.
- Track 14, Fire Drones Show: the supplied annotation
  `[Instrumental with Non-Lyrical Vocals]` is preserved as an annotation.
- Track 22, End, Vol. 1: both spoken introductions and the Drum Solo and
  Extended Drum Solo labels are retained as supplied.

## Website integration

Import lyrics at build time from the same reviewed, pinned repository
snapshot as the catalog. For a recording, extract the fragment of its `@id`
and read `lyrics/<fragment>.txt` only when that file exists. Missing files
mean text has not been supplied; do not substitute another recording's text.
Render text with preserved line breaks and suitable Arabic directionality.

Adding files to this repository does not deploy the website or establish
that the words have been checked against the audio recording.

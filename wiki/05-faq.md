# FAQ

## Is this the actual Big Top Circus game?

No. The original `.rpf` does not survive in this archive, and even
where it did, this project distributes only an original fan-made
browser interpretation plus documentation. No original code, assets,
or binaries are included.

## Why only five of the ten acts?

The recovered catalog lists ten acts, but binary contents (rules,
objectives, tuning) are undecoded. The remake implements the five acts
with the clearest skill-based interpretations and documents the rest
as future work in `TODO.md`.

## How is scoring determined?

Each act produces a score normalized against a par value into a
0–100 crowd meter. The show rating compares total score to the sum
of act pars. These values are original design choices, not recovered
tuning.

## Can I play it?

Yes — open `game/index.html` in any modern browser, or serve the
`game/` directory with any static file server. Controls are listed
in-game and in `README.md`.

## Where does the information come from?

The five `Documentation/*.docx` files in the source zip, which are
generated analysis quoting recovered strings and paths from
`BTC0.2.2380.rpf`. See `wiki/02-source-and-provenance.md`.

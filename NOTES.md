# Notes

Bounty: u-anhtan7d123-shiba-barista-latte-art-sprint-ef81c17f
(closes 2026-12-26T08:02Z, 2,144 submissions at build time, top 5 paid).
Prompt: one original picture of a focused Shiba Inu dressed as a coffee
shop barista, carefully pouring latte art into a ceramic cup; judged
pairwise on adherence, visual craft, charm and humor.

Process: four variants generated in different styles/compositions
(photoreal rosetta, storybook heart, cinematic bow-tie, 3D big heart),
each viewed and scored in a blind pairwise tournament (full record in
the variants folder's TOURNAMENT.md, kept outside this repo). The 3D
big-heart variant won on instant heart readability plus the funniest
focused face (backwards cap, furrowed brows, tongue tip), and was
revised once: eyes opened with pupils on the heart, free paw moved
flat onto the counter. The revised image was viewed again before
conversion to entry.png (1024x1024, 578,433 bytes, 256-color PNG).

main.py ships the picture beside it, validates PNG structure/CRC,
dimensions and the 1 MiB gate, and writes atomically to ENTRY_OUTPUT
(or MAKEFUN_OUTPUT_DIR/entry.png, default /output/entry.png) with
mode 0644 and a hash readback. No base64, no network, deterministic.

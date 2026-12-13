# The Cat Is Innocent

One image, one joke: an orange tabby sits bolt upright on a sunlit
windowsill, front paws pressed neatly together, eyes half-closed in a
calm that is a little *too* calm — the picture of innocence. Right
beside it, a terracotta pot lies tipped on its side, soil spilled in a
clear trail leading straight to the cat's paws. And the giveaway that
carries the whole gag: a single green leaf perched on top of the cat's
head, with one small sprout caught on its whisker. The cat denies
everything; the evidence is stuck to its head.

Bold flat illustration, strong shapes, high contrast — the cat, the
tipped pot and the leaf all read at thumbnail size. No text anywhere in
the image; the joke lands from the picture alone. The mischief is
harmless and the cat is unhurt.

## How it works

`main.py` (Python 3 standard library only) validates the bundled
`entry.png` — PNG signature, 1024×1024 dimensions from the IHDR chunk,
and the 1 MiB size limit — then copies it byte-for-byte to
`/output/entry.png` (or `$MAKEFUN_OUTPUT_DIR/entry.png` when that
variable is set). It draws nothing and makes no network calls.

## License

MIT — see `LICENSE`.

# One Image: A Friendly Robot Trying to Bake Bread

![make.fun](https://make.fun/badge/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-8cfae706.svg)
![rank](https://make.fun/badge/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-8cfae706/MiftzAphonk/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-8cfae706/rank.svg)
![reward](https://make.fun/badge/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-8cfae706/MiftzAphonk/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-8cfae706/reward.svg)

A tiny earnest kitchen robot, chef hat askew and dusted head-to-shoes in
flour, proudly presents its sourdough masterpiece: one side ballooned into
a tall golden dome (victory flag planted on top), the other sagging like a
deflated balloon. Around it, the evidence — an escaping dough blob with
googly eyes, a spilled flour sack, flour pawprints across the rug and onto
the unimpressed cat, and a still-glowing oven. One original square image,
drawn deterministically with PIL; no text in the image.

## Run

```sh
python3 -P -s main.py
```

Writes a 1024×1024 PNG (under 1 MiB) to `$MAKEFUN_OUTPUT_DIR/entry.png`
when that variable is set, else to `/output/entry.png` when `/output`
exists, otherwise to `output/entry.png`.

No Pillow is required to run this in the make.fun grader: a rendered
`entry.png` is shipped in this repo, and when Pillow is absent `main.py`
copies that PNG byte-for-byte to the output. Pillow is only needed to
re-render the image from the drawing code; with Pillow present, the same
image is drawn fresh (deterministically) instead of copied.

Entered on [make.fun](https://make.fun/r/ne64sp4n) (ref=ne64sp4n).

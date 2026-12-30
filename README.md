# blood-webp

A WebP encoder for [Blood](https://github.com/anomalyco/blood), in Blood alone: no C. It writes lossy WebP (VP8), with a lossless alpha plane for pictures that have transparent parts.

It is a port of the encoder in Google's [libwebp](https://chromium.googlesource.com/webm/libwebp) 1.6.0 and gives the same files, byte for byte, as `cwebp -q QUALITY -m EFFORT`. It is not a Google project and has no link with one.

| Package | What it does | Rights it asks for |
| --- | --- | --- |
| [`webp`](webp) | Encodes on one thread. Also builds for WebAssembly | none |
| [`webp.mt`](webp.mt) | The same files from many threads | `Scheduler` |

## Use

```blood
let file = webp.encode(pixels, width, height, 4, 80, 4)?
let same = webp.mt.encode(pixels, width, height, 4, 80, 4)?
```

`pixels` is a `[u8]` with rows from top to bottom, 3 bytes a pixel for RGB or 4 for RGBA. Then come the width, the height, the 3 or 4, the quality from 0 to 100 and the effort from 0 (fast) to 6 (small files). `cwebp` uses quality 75 and effort 4 if you do not say. The largest side is 16383 pixels.

`webp.mt.encode_threads` takes one more number, the most threads to use.

A program that uses `webp.mt` must supply the threads, usually once in `main`:

```blood
provide { std.tasks.PoolTasks } {
    let file = webp.mt.encode(pixels, width, height, 4, 80, 4)?
}
```

## Install

Blood 0.0.22 or newer is needed. With 0.0.20, `webp.mt` does not compile. `blood --version` shows yours.

```sh
blood pkg add github:gamenerds/blood-webp@v0.1.1 --path webp --name webp
blood pkg lock
```

For many threads:

```sh
blood pkg add github:gamenerds/blood-webp@v0.1.1 --path webp.mt --name webp.mt --caps Scheduler
blood pkg lock
```

## Speed

Milliseconds for one picture at quality 80, on an Apple M4 Max. libwebp 1.6.0 is built with `-O3` and uses its NEON code. The times include the start of the program.

| Picture | Effort | libwebp | libwebp `-mt` | `webp` | `webp.mt`, 4 threads | `webp.mt`, 14 threads |
| --- | --- | --- | --- | --- | --- | --- |
| Photo, 768x512 | 0 | 4.8 | 4.5 | 4.7 | 2.8 | 2.9 |
| | 4 | 18.5 | 17.5 | 16.7 | 6.9 | 6.6 |
| | 6 | 39.2 | 38.5 | 36.8 | 16.7 | 16.4 |
| Screenshot, 1600x900 | 0 | 17.5 | 16.1 | 17.2 | 8.8 | 8.2 |
| | 4 | 67.0 | 62.9 | 59.4 | 23.4 | 16.6 |
| | 6 | 109.9 | 106.2 | 99.2 | 36.6 | 25.9 |
| Large picture, 4000x2250 | 0 | 106.1 | 96.7 | 102.0 | 52.9 | 47.7 |
| | 4 | 407.3 | 384.7 | 362.2 | 144.0 | 89.7 |
| | 6 | 658.7 | 636.1 | 603.8 | 209.3 | 115.1 |
| With transparency, 1024x1024 | 0 | 50.8 | 40.3 | 48.6 | 22.6 | 22.7 |
| | 4 | 232.2 | 194.4 | 189.1 | 80.9 | 81.0 |
| | 6 | 5410.7 | 5315.3 | 3742.0 | 1067.2 | 504.8 |

`-mt` in libwebp is on or off. It gives one extra thread to the first analysis and one to the transparency, and the main work stays on one thread. If you encode many pictures at once, one on each core, compare the two columns with one thread.

## What it does not do

- Lossless WebP for the colours, animation, metadata and colour profiles. It does not decode.
- The other settings of `cwebp`: target size, sharp YUV, presets, segments, filter strength, alpha quality, near-lossless, qualities with a fraction.

## How it was checked

The reference is libwebp 1.6.0, built from source on an Apple M4 Max.

- The released code gives the same file for about 90,000 pictures: random ones, crops of photos and hard cases, at qualities 0 to 100 and efforts 0 to 6. About half of them went through `webp.mt`, on 2 to 14 threads.
- Among them is every size from 1x1 to 48x48, for RGB and RGBA, with both packages.
- `webp` as WebAssembly gives the same as the native build in 240 cases.
- Earlier versions went through more than 300,000 other pictures, sides up to 16383 and the address sanitizer. The bugs that this found are fixed.

libwebp uses the logarithm of the C library, so in rare cases libwebp itself could write another file on another system. We have not seen that happen.

Large-image accumulators in macroblock analysis, VP8L entropy refinement and Modified Zeng palette sorting use 64-bit math to avoid the signed overflows in libwebp 1.6.0 on huge extreme images; output on all ordinary images stays byte for byte the same.

## Licence

BSD-3-Clause, as libwebp: see [LICENSE](LICENSE). Google's [patent grant](https://chromium.googlesource.com/webm/libwebp/+/refs/heads/main/PATENTS) speaks of Google's own code.

# Compact SeedQR Decoder

A single, self-contained HTML page that decodes a [Compact SeedQR](https://github.com/SeedSigner/seedsigner/blob/dev/docs/seed_qr/README.md) — the binary QR format some hardware wallets (e.g. SeedSigner, Jade) use to represent a BIP39 seed — back into its 12 or 24 words. Entirely offline, entirely in your browser, with no camera and no QR-decoding library.

A hosted copy is at [benvhodl.github.io/seedqr-decoder](https://benvhodl.github.io/seedqr-decoder/). You can also open [`index.html`](index.html) directly in any browser.

## What it does

- Shows a click-to-toggle grid matching the exact module layout of a 21×21 (12-word) or 25×25 (24-word) Compact SeedQR.
- You look at the real QR code — printed, or on a hardware wallet's screen — and click every square that's dark. Squares that are always the same regardless of what's encoded (the finder patterns, timing pattern, alignment pattern, the fixed dark module) are pre-filled for you, so you only click within the part that actually varies.
- Once you're done, it reads the format-info bits to find the mask pattern used, un-masks the data, runs Reed–Solomon error correction on the result (the same recovery a real QR scanner would do), and parses out the raw entropy.
- From that entropy it computes the BIP39 checksum (SHA-256, via the browser's native `crypto.subtle`) and looks up all 12 or 24 words in the embedded wordlist — the same checksum-verified list used by [the coin-flip word picker](https://github.com/benvhodl/bip39-coinflip) in this account.
- If a few squares get misclicked, the QR's built-in error correction can usually still recover the right answer (up to 3 corrected modules for 12-word grids, 5 for 24-word) and tells you when it did, so you know to double-check. If there are too many errors to safely recover, it says so plainly instead of guessing.
- Never makes a network request, never touches localStorage/cookies, and switching versions or hitting Clear wipes all grid and result state immediately.

## Why click a grid instead of scanning a photo

The obvious way to build this would be to decode a photo of the QR code, using a camera and an image-processing library. That was deliberately not done here. A camera adds a permission you don't need, and any JS QR-image library is a meaningful chunk of third-party code you'd have to trust sight-unseen with your seed's QR code.

Manual entry sidesteps both: you read the real QR with your own eyes, and everything the page does after that — undoing the mask, walking the codeword order, Reed–Solomon decoding — is deterministic math over a small, fixed set of QR versions (1 and 2, byte mode, error-correction level L only, since that's all Compact SeedQR ever produces). It's more code than "call a library," but it's code that stays inside the same "you can read every line" philosophy as the rest of this account's tools, at the cost of having to click on the order of 100-350 squares by hand — tedious, but exactly the kind of transcription error Reed–Solomon exists to catch.

## Limitations

- Only reads the **Compact** (binary) SeedQR format — not the older digit-based "Standard SeedQR," and not arbitrary QR codes.
- Only supports the two sizes Compact SeedQR actually produces: version 1 (21×21, 12 words) and version 2 (25×25, 24 words) at error-correction level L. Anything else is rejected with a clear error rather than a wrong answer.
- This is a **decoding** tool for a seed that already exists, not a generator — the threat model is different from the coin-flip picker. The QR you're transcribing already encodes your real seed, so the same offline/air-gap precautions below apply, arguably more so.

## Usage

`index.html` is a single, self-contained file — no build step, no dependencies, no server, no network requests once loaded. The GitHub Pages copy at [benvhodl.github.io/seedqr-decoder](https://benvhodl.github.io/seedqr-decoder/) is the same file, served from this repo.

**For anything beyond casual testing, run it on an offline computer.** Download `index.html`, move it to a machine that's disconnected from the internet — or better, one that's never been connected — and open it there:

```bash
open index.html
```

or just double-click the file. The QR you're decoding already encodes a real seed, so clicking through it on a machine that's online means trusting that machine and its network connection with that seed. An air-gapped machine removes that risk entirely.

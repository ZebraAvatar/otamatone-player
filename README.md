# Otamatone sheet player

Load sheet music (photo, PDF, MusicXML, MIDI or ABC), or paste a melody copied from Hooktheory, and hear it in an Otamatone-style voice. Everything runs in the browser, so your sheet music stays on your device.

**Play it:** https://zebraavatar.github.io/otamatone-player/

A hobby project, not connected with the makers of the Otamatone.

## Publishing

Every commit to `main` publishes itself in about a minute, except commits that only change this README. To publish by hand, go to Actions > **Publish site** > **Run workflow**. Don't use Re-run on an old run after an edit: it publishes the old version.

In Settings > Pages, Source has to be **GitHub Actions**. The workflow downloads the picture reader's models, which are too large to keep in the repo. When publishing by hand, you can untick the box to leave the reader out; the other file types still work.

## What's inside

- `index.html`: the whole player.
- `reader/`: [homr-ts](https://github.com/qbm5/homr-ts) 0.2.1, unmodified. It turns pictures of sheet music into MusicXML. The player only sends it messages.
- `vendor/`: PDF.js, fflate, lamejs and the Fredoka typeface.

## Licenses

The player (`index.html` and the workflow) is under the MIT license in `LICENSE`. These parts are not:

- `reader/` is AGPL-3.0 with the homr app permission: see `reader/LICENSE`, `reader/LICENSE_EXCEPTION.md` and `reader/NOTICE.md`.
- The models added when publishing are CC BY-SA 4.0.
- `vendor/` files keep their own licenses, included beside them: Apache-2.0 (PDF.js), MIT (fflate), LGPL (lamejs), OFL (Fredoka).

Uses homr (https://github.com/liebharc/homr), licensed under AGPL-3.0. homr model weights by the homr contributors, https://github.com/liebharc/homr, licensed under CC BY-SA 4.0. decoder_loop.onnx is modified by homr-ts.

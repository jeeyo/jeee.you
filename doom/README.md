# jeee.you/doom

The game client of [isere-doom-worker](https://github.com/jeeyo/isere-doom-worker). `index.html` is its `client/index.html`; change it there and copy it here.

`dist/` is [cloudflare/doom-wasm](https://github.com/cloudflare/doom-wasm/tree/65e0d3ae2ffa604155eebd96ed40da6567bd08f4) at commit `65e0d3a`, unmodified and built with [`client/build-wasm.sh`](https://github.com/jeeyo/isere-doom-worker/blob/main/client/build-wasm.sh). It is under the GPL-2.0 (`dist/COPYING.md`); that commit is its source. The game data, FreeDM (BSD), isn't here: the server fetches it from [Freedoom's release](https://github.com/freedoom/freedoom/releases/tag/v0.13.0).

# jeee.you

The directory page at [jeee.you](https://jeee.you): a list of [isère](https://github.com/jeeyo/isere) showcases, each running on real hardware through Cloudflare Tunnel.

| Path | Showcase | Repository |
|---|---|---|
| `/ha.mr` | ha.mr's link compressor on an NXP FRDM-K64F | [`jeeyo/isere-ha.mr`](https://github.com/jeeyo/isere-ha.mr) |
| `/guestbook` | a guestbook keeping its messages in Postgres over TLS 1.3, on an NXP FRDM-K64F | [`jeeyo/isere-guestbook`](https://github.com/jeeyo/isere-guestbook) |
| `/doom` | the WebSocket message router behind multiplayer Doom, on an NXP FRDM-K64F | [`jeeyo/isere-doom-worker`](https://github.com/jeeyo/isere-doom-worker) |

## How it's served

```
browser ── https://jeee.you ── Cloudflare ── Cloudflare Tunnel ── cloudflared
                                                                     ├── /doom/api/…     → the FRDM-K64F board
                                                                     └── everything else → index.html and doom/ (nginx)
```

The one board runs one showcase at a time, now `/doom`. The game itself runs in the browser, from [`doom/`](doom/README.md); the board relays the players' packets.

## Adding a showcase

1. Name it `isere-<name>`, and give it a path prefix of its own, `/<name>`, served under that prefix by its app.
2. Route the prefix to it in `cloudflared`'s ingress (`jeeyo/home`), and let `cloudflared` reach it in the NetworkPolicy.
3. Add it to `index.html` and to the table above.

To preview the page: `python3 -m http.server 8000`, then open `http://localhost:8000/`.

## Licence

Apache-2.0 (`LICENSE`), except `doom/dist/`, which is GPL-2.0 (`doom/dist/COPYING.md`).

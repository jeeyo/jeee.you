# jeee.you

The directory page at [jeee.you](https://jeee.you): a list of [isère](https://github.com/jeeyo/isere) showcases, each running on real hardware at home. The whole site is `index.html`.

| Path | Showcase | Repository |
|---|---|---|
| [`/ha.mr`](https://jeee.you/ha.mr) | ha.mr's link compressor on an NXP FRDM-K64F | [`jeeyo/isere-ha.mr`](https://github.com/jeeyo/isere-ha.mr) |

## How it's served

```
browser ── https://jeee.you ── Cloudflare ── Cloudflare Tunnel ── cloudflared (home cluster)
                                                                     ├── /ha.mr…        → the FRDM-K64F board
                                                                     └── everything else → index.html (nginx)
```

- A pod in the home cluster pulls this repository every minute (git-sync) and serves `index.html` at `/` with nginx, so a push to `main` is live within a minute. Nothing else in the repository is served. The manifests (the ArgoCD app `jeee.you`, `cloudflared`'s routes, the NetworkPolicies) are in `jeeyo/home`, `k8s/manifests/jeee.you/`.
- Links made before ha.mr moved under `/ha.mr` (`jeee.you/#<payload>`) are sent on to `/ha.mr/` by the page's first script, since a `#` never reaches a server.

## Adding a showcase

1. Name it `isere-<name>`, and give it a path prefix of its own, `/<name>`, served under that prefix by its app.
2. Route the prefix to it in `cloudflared`'s ingress (`jeeyo/home`), and let `cloudflared` reach it in the NetworkPolicy.
3. Add it to `index.html` and to the table above.

To preview the page: `python3 -m http.server 8000`, then open `http://localhost:8000/`.

## Licence

Apache-2.0 (`LICENSE`).

# jeee.you

The directory page at [jeee.you](https://jeee.you): a list of [isère](https://github.com/jeeyo/isere) showcases, each running on real hardware at home.

| Path | Showcase | Repository |
|---|---|---|
| [`/ha.mr`](https://jeee.you/ha.mr) | ha.mr's link compressor on an NXP FRDM-K64F | [`jeeyo/isere-ha.mr`](https://github.com/jeeyo/isere-ha.mr) |

## How it's served

```
browser ── https://jeee.you ── Cloudflare ── Cloudflare Tunnel ── cloudflared (home cluster)
                                                                     ├── /ha.mr…    → the FRDM-K64F board
                                                                     └── everything else → this page (nginx)
```

- `site/index.html` is the whole site. Links made before ha.mr moved under `/ha.mr` (`jeee.you/#<payload>`) are sent on to `/ha.mr/` by its first script, since a `#` never reaches a server.
- `kustomization.yaml` turns `site/` into a ConfigMap, served by `deploy/directory.yaml` (unprivileged nginx, read-only, no service account token). ArgoCD deploys it from this repository into the `jeee-you` namespace; the ArgoCD app, the `cloudflared` routes and the NetworkPolicies are in `jeeyo/home` (`k8s/apps/wave-3/jeee-you-directory.yaml`, `k8s/manifests/jeee-you-resources/`).

## Adding a showcase

1. Give it a path prefix of its own, `/<name>`, served under that prefix by its app.
2. Route the prefix to it in `cloudflared`'s ingress (`jeeyo/home`), and let `cloudflared` reach it in the NetworkPolicy.
3. Add it to `site/index.html` and to the table above.

To preview the page: `python3 -m http.server -d site 8000`, then open `http://localhost:8000/`.

## Licence

Apache-2.0 (`LICENSE`).

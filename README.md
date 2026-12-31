# rscribe.ai

Static site for Rscribe, served by GitHub Pages at https://rscribe.ai. No build step: edit the files and push to `main`.

- `index.html`: the front page. `features.html`: every feature with its status. `style.css`: both.
- `video/one-fault.mp4` is act 3 (17:44 to 19:28) of `video/full-tour.mp4`, the feature video of 27 December 2026.
- Screenshots come from the feature guide in the `rscribe` repo and show sample data.
- Claims carry their limits, and figures come from `evals/` in the `rscribe` repo. When a status changes, change it on both pages, with the date.

## DNS (at the domain registrar)

Apex `rscribe.ai`, four A records:

```
185.199.108.153
185.199.109.153
185.199.110.153
185.199.111.153
```

Optional AAAA: `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`.

`www` → CNAME `ovation-swe.github.io`.

Once DNS resolves, turn on **Enforce HTTPS** in the repo's Settings → Pages.

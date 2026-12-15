# rscribe.ai

Static site for rScribe, served by GitHub Pages at https://rscribe.ai. No build step: edit `index.html` and push to `main`.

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

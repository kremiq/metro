# metro

Statické mapy nasadené na Cloudflare Workers (statické súbory z `public/`, konfigurácia `wrangler.jsonc`).

- `/` – mapa metra Praha (linky A, B, C)
- `/d1-nabijacky.html` – nabíjačky pre elektroautá do 2 km od D1 (Bratislava – Liptov)

## Verzia a automatické obnovenie

Verzia je v `public/version.json` a v `<meta name="app-version">` každej stránky.
`public/app-version.js` ju zobrazí vľavo dole a každú minútu (aj pri návrate na kartu) kontroluje
`version.json` na serveri. Keď je tam iná verzia, stránka sa sama obnoví.

Pred každým vydaním zvýšte verziu:

```bash
scripts/bump-version.sh          # 1.1.0 -> 1.1.1
scripts/bump-version.sh 1.2.0    # konkrétna verzia
```

# Nabíjačky pri D1

Mapa nabíjacích staníc pre elektroautá priamo na diaľnici D1 (Bratislava – Liptov) alebo najviac 2 km od nej.
Dáta (trasa D1 aj nabíjačky) sa načítavajú živo z OpenStreetMap cez Overpass API priamo v prehliadači.

Statický web nasadený na Cloudflare Workers: súbory z `public/`, konfigurácia `wrangler.jsonc` (Worker `d1-nabijacky`).

## Verzia a automatické obnovenie

Verzia je v `public/version.json` a v `<meta name="app-version">` stránky.
`public/app-version.js` ju zobrazí vľavo dole a každú minútu (aj pri návrate na kartu) kontroluje
`version.json` na serveri. Keď je tam iná verzia, stránka sa sama obnoví.

Pred každým vydaním zvýšte verziu:

```bash
scripts/bump-version.sh          # 1.0.0 -> 1.0.1
scripts/bump-version.sh 1.1.0    # konkrétna verzia
```

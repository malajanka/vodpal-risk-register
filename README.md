# VODPAL risk register — artefakt

Samostatný HTML registr hodnocení rizikovosti psychoaktivních látek podle
**kritérií VODPAL v4** (schůzka 25. 11. 2026; číslování kritérií 2 a 3 podle
podkladu pro externí experty, potvrzeno 30. 11. 2026).

## Obsah

- `index.html` — samotný artefakt, stačí otevřít v prohlížeči. Jedna
  karta na látku, uvnitř hodnocení podle deseti skórovaných kritérií v4 po
  modelových uživatelích, modifikátory, kontext a popis látky.
- `findings/` — strojové podklady (`findings_<látka>.json`) pro každou látku:
  evidence se zdroji, stupně signálů, zdůvodnění a jistota (pravidlo S8),
  kompletní `hodnoceni_v4`.

## Látky (7)

alkohol (2 modeloví uživatelé) · kokain · kratom (2 modely) · kava kava ·
THC-P · kannabihexol (THCH) · THCB — celkem 9 hodnocení.

## Jazyk stránky

HTML artefakt (`index.html`) je lokalizován do češtiny (včetně popisků a doporučení); doslovné citace zdrojů (věty z abstraktů s PMID, termíny MedDRA, názvy studií) zůstávají v angličtině. Soubory `findings/*.json` jsou strojový zdroj v angličtině.

## Jak číst stupně

Škála 1–5. Jde o **strojový návrh ke kontrole**, ne finální expertní hodnocení.
Stavy: `návrh`, `k posouzení`, `expertní odhad`, `evidence u jiného modelu`,
`evidence přiřazena jinam`, `nedostatek dat` (vždy s důvodem, pravidlo S3).
Značky: `?` = stupeň jen na neklinické evidenci, `!` = zdroje si odporují.
Části v4 zatím nepotvrzené (S1, S2, S5, kritérium 5 aj.) jsou v registru
výslovně označené.

## Původ a aktualizace

Zdrojový projekt: `bdpal_ra`, větev `worktree-vodpal-kriteria-v4`. Registr se
aktualizuje skriptem `sync_register_v4.py` z `findings_*.json` (jediný zdroj
pravdy pro kritéria je `kriteria_v4.py`). Tento artefakt je export stavu
k 21. 12. 2026 včetně kokainu jako 7. látky.

Repozitář je privátní — přístup přes pozvání (collaborator).

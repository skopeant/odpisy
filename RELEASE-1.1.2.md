# Odpisy / Weeding 1.1.2

## CZ
- Menší písmo úbytkového seznamu přibližně o 1 pt.
- Úplná hlavička na každé stránce; korekce fragmentu záhlaví na konci stránky.
- Kompaktní sloupce, CSV, workflow a závislosti beze změny.

## EN
- Approximately 1 pt smaller weeding-list fonts.
- Complete header repeated on every page; correction for a clipped header fragment at page boundaries.
- Compact columns, CSV, workflow and dependencies unchanged.

## Verification / Ověření
The preceding print revision produced 37 items on four pages (10/10/10/7). Final fragment correction still needs print-preview verification. / Předchozí tisková verze měla 37 jednotek na čtyřech stranách (10/10/10/7). Konečnou korekci je nutné ověřit.

```powershell
npm version 1.1.2 --no-git-tag-version --ignore-scripts --allow-same-version
npm run test:workflow
eca build
eca start
```

Keep the locally maintained dependency lockfile. / Zachovejte lokální bezpečnostně aktualizované závislosti.

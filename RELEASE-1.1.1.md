# Odpisy / Weeding 1.1.1

## Aktualizace / Update

Toto je opravná aktualizace 1.1.0. Balíček se změnami záměrně neobsahuje `package.json` ani `package-lock.json`, protože správce již provedl další bezpečnostní aktualizaci závislostí ve své pracovní kopii. Po rozbalení změn do kořene repozitáře aktualizujte pouze číslo verze:

```powershell
npm version 1.1.1 --no-git-tag-version --ignore-scripts
npm run test:workflow
eca build
eca start
```

This maintenance update deliberately excludes `package.json` and `package-lock.json` to preserve the maintainer's security-updated dependencies. Bump only the local package version using the command above. Do not downgrade or reinstall dependencies solely for this patch.

## Opravy / Fixes

- Kompaktní tisk úbytkového seznamu a popisky podle jazyka aplikace / Compact weeding list with language-specific labels.
- Doplnění překladů hlavní obrazovky / Additional main-screen translations.

- Záložní překlady CZ/EN / Czech and English fallback labels.
- Oddělení vybraného setu a poslední operace / Selected-set and operation-monitor isolation.
- Vymazání starého náhledu při změně fáze nebo setu / Clear stale previews on phase or set selection changes.
- Historie rozlišuje původní chybu a ověřenou ruční nápravu / History distinguishes original failed attempts and verified manual recovery.
- Převzetí po dokončeném WO v PSB / PSB-only recovery after completed WO, before move.
- Tělo chybové odpovědi dostupné z SDK v diagnostice / SDK-exposed error response body in diagnostics, up to 16,384 characters and a truncation flag.

## Ověření v PSB / PSB verification

- [ ] Zkontrolovat `excludedWeeded`, `diagnosticDownload`, `phase_wo`, `stage_complete` v češtině i angličtině / Confirm translated labels in both languages.
- [ ] Přepnout mezi původními sety a fázemi 2/3 a 3/3; ukončený job z jiného setu se nemá zobrazovat jako aktuální. Neuzavřený pokus musí zůstat dostupný / Switch sets and phases; a completed job belonging to a different set must not appear as current. An unresolved attempt must remain accessible.
- [ ] V Historii vybrat původní pevný set s neúspěšným úbytkováním a úspěšným WO, před přesunem; načíst jeho detail. Vyplnit přesný název a zvolit ověření ruční nápravy / In History select the original itemized set with failed weeding and completed WO, before move; open its details, enter its exact name and verify recovery.
- [ ] Ověřit, že historie 1/3 uvádí dokončení po ruční nápravě, uchová původní chybu a instance a nezmění výsledek 2/3. V Monitor Jobs nesmí přibýt M18 a údaje jednotek musí zůstat stejné / Confirm phase 1/3 shows verified recovery and preserves the original error and job ID; WO remains completed, no new M18 runs and item data stay unchanged.
- [ ] Ověřit, že neúplné údaje, jiný WO nebo změněné členství odmítnou převzetí / Confirm incomplete data, wrong WO or changed membership reject recovery.
- [ ] U běžné dávky ověřit všechny tři fáze / Verify all three phases on a regular batch.

## Omezení / Limitations

- Historický zápis do metadat zůstává omezený na PSB. Nové převzetí po WO není určeno pro set s již zahájeným přesunem. / Historical metadata updates remain PSB-only. New recovery after WO is not offered for a set whose move has already been initiated.
- U starých setů nemusí existovat původní lokální seznam PID. V tom případě se ověří pouze aktuální členství pevného setu, evidované počty fází, stav jobů a živé údaje; příznaky v metadatech rozlišují dostupnost původních snapshotů. / Old sets may lack original local PID snapshots. In that case the check uses current fixed-set membership, recorded phase counts, job states and live data; metadata flags disclose snapshot availability.
- Diagnostika zachytí jen to, co předá SDK. Starší odpovědi nelze zpětně získat. Podrobné tělo chyby a XML požadavku jsou uchovávány pouze u nejnovějších tří ukončených pokusů; exportujte diagnostiku včas. / Diagnostics can only retain what the SDK exposes. Past bodies cannot be recovered; full bodies and request XML are retained for the three latest closed attempts. Export diagnostics promptly.
- 33/33 simulovaných regresních scénářů prošlo v přípravném prostředí. Kompaktní rozložení správce prakticky vyzkoušel; finální sestavení a další provozní testy zůstávají k ověření. / All 33 mocked regression scenarios passed in the preparation environment. The maintainer tested the compact layout; the final build and further live verification remain pending.

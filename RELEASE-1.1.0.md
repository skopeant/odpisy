# Odpisy / Weeding 1.1.0 — verze připravená k ověření v PSB

Výchozí zdroj: GitHub archiv 27e2c974fc5c2c1a664e94683e8bdebd70f377ed (1.0.1). Nová verze je zdrojový balíček, nikoli sestavený či zveřejněný release. Před nasazením zálohujte pracovní kopii a konfiguraci aplikace.

## Lokální sestavení

V kořeni projektu (v PowerShellu, se stávajícím lokálním config.json pro PSB):

```powershell
npm ci
npm run test:workflow
npm audit
eca build
eca start
```

Nespouštějte `npm audit fix --force`. SDK i lockfile závislostí zůstávají na výchozích verzích. Bezpečnostní audit a kompatibilní aktualizace budou další samostatný krok; zde nebyl přístup k npm registru (npm ci --offline: ENOTCACHED). Nezaměňujte výsledky simulace za reálný build. Manifest neobsahuje pole verze; číslo je v package.json, package-lock.json a UI.

## Nastavení řady

V konfiguraci Cloud App zadejte přesný název řady v Almě pro danou knihovnu a prostředí, stiskněte Přidat / změnit mapování a Uložit. Další potvrzování řady ani vkládání XML se nevyžaduje. Původní ochrana importu konfigurace mezi prostředími zůstává.

## Neúspěšná operace

1. Zkontrolujte zpracování. U ukončeného jobu je zobrazen skutečný stav Almy, případně diagnostické události a kontrola členů.
2. Stáhněte diagnostiku podle potřeby; obsahuje identifikátory a XML požadavku, nikoli autorizační hlavičky. Nakládejte s ní jako s interním provozním záznamem.
3. Ukončení pokusu: potvrďte přesný název setu. Pokud požadujete také smazání setu, zaškrtněte volbu a potvrďte kontrolu Monitor Jobs. Aplikace ověří stav jobu, identitu a členství setu, a u mazání i to, že žádná jednotka nemá úbytkové údaje a zůstala v očekávaném stavu. Set s úspěšnou nebo navazující fází se nemaže. Nikdy se nemažou fyzické jednotky ani záznamy jobů v Alma Monitor Jobs.
4. Znovu načtěte tutéž sbírku. Do nového seznamu patří jen položky bez čísla i data, odpovídající dosavadnímu WO a vyhledávacím podmínkám. Neúplné údaje vyžadují ruční kontrolu a neblokují ostatní nové jednotky. Skutečně neplatný důvod u způsobilé jednotky zůstává STOP.
5. Při opakování původního setu je nutná kontrola Monitor Jobs, potvrzení původního setu. Při existenci jakýchkoli úbytkových údajů se nový POST odmítne. Pro starý set bez známého plánovaného data není opakování dovoleno; lze ukončit pokus nebo převzít ruční nápravu.
6. Ruční náprava: všechny původní jednotky musí mít číslo a stejné platné datum, jedinečná čísla v rámci setu, správný WO, knihovnu, lokaci a důvod. V PSB se ukládá samostatný marker ODPISY_RECOVERY_V1, původní neúspěšný stav se nepřepisuje. Poté lze zvolit původní set ve druhém kroku.
7. Neznámý výsledek POST bez instance ID se nikdy automaticky neopakuje. Využijte původní postup ověření v Monitor Jobs. Známé odpovědi 402222 a 4022150 se naopak označují jako odmítnutý pokus, pokud SDK poskytne konkrétní kód v HTTP 400.

Historie ukončených pokusů je v uživatelském nastavení Almy (posledních 50 pokusů, úplné XML u posledních tří); starší záznamy podle potřeby exportujte. Dosavadní zápisy fází do metadat setu zůstávají omezeny na PSB. V produkci je obnova evidována v uživatelském nastavení, nikoli v poznámce setu. Set, jehož odstranění či uzavření nelze potvrdit, zůstává blokovaný do nápravy. Neprobíhají dva zápisové joby současně v jednom uživatelském stavu. Globální atomický zámek mezi různými uživateli nebo externími ručními joby není zajištěn.

## Akceptační testy v PSB (zatím neprovedeny)

- [ ] UBMI/U1: dvě již úbytkované jednotky + jedna nová → v seznamu, tisku, CSV a setu pouze jedna; žádný chybný důvod u vynechaných.
- [ ] Všechny jednotky již mají čísla/data → žádný nový POST; zobrazen počet vynechaných.
- [ ] Jednotka pouze s číslem nebo pouze datem → vynechána, samostatné upozornění.
- [ ] Neplatný důvod u nové jednotky → STOP.
- [ ] Opakované úbytkování stejné sbírky po úspěchu prvního kroku bez dokončení kroků 2 a 3.
- [ ] Chybná řada → neúspěšný job, okamžitý stav failed, export diagnostiky. Ukončit bez mazání; další sbírka i stejná sbírka dostupné.
- [ ] Neúspěšný set bez změněných jednotek → zkušební smazání; ověřit, že set zmizel, jednotky i job zůstaly.
- [ ] Částečně úspěšný job → mazání a opakování celého setu odmítnuto; po uzavření nový seznam jen nezměněných jednotek.
- [ ] Převzít ručně opravených 13 jednotek FBMI (1597343200009903, pokud stále existuje a má očekávaný stav); ověřit krok 2 a 3 bez přečíslování.
- [ ] Odmítnutí 402222/4022150 → stav failed, ne post_maybe_sent; žádné automatické opakování.
- [ ] Výpadek spojení při POST → post_maybe_sent, bez dalšího POST; ruční potvrzení Monitor Jobs.
- [ ] Obnovení po zavření aplikace, historie, navazující kroky, opětovné otevření ukončeného pokusu.
- [ ] Import z jiného prostředí: původní ochrana importu zůstává; běžný odpis nevyžaduje další potvrzení řady.
- [ ] CZ/EN kontrola všech nových obrazovek v úzkém panelu.
- [ ] Reálný eca build / eca start / npm audit a posouzení závislostí.

## Co je ověřeno mimo Almu

`npm run test:workflow`: 19/19 regresních kontrol se simulovaným SDK/API. Kontrola TypeScriptu s dočasnými deklaracemi SDK bez chyb. Původní M18 XML šablony jsou shodné po bytech, platné XML: NUMBER 174 parametrů, MOVE 173, WO 171; `empty_field` zachováno. CZ/EN JSON má shodné klíče. Nejde o kompilaci Angular šablon ani o test v Almě. Zbývá ověřit skutečné odpovědi API (zejména eventy, DELETE a metadata), plný build, minimální oprávnění, aktuální pracoviště, souběh více uživatelů a bezpečnostní aktualizace. Úplná lokalizace starších českých hlášek a automatické rozdělení částečně úspěšného setu do opravného setu nejsou součástí této verze; nezměněné jednotky lze po uzavření znovu načíst jako novou dávku.

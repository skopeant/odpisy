# Alma Odpisy – Weeding

**Česky** | [English](README.md)

**Verze: 1.1.0 (před ověřením v PSB).**

Cloud App pro řízené úbytkování fyzických jednotek v Ex Libris Alma. Podporuje více knihoven, samostatné mapování sbírek a úbytkových řad, pevné sety, historii jobů, tisk a CSV.

## Čtyři záložky

1. **Úbytkování** – knihovna a původní sbírka; vyhledání jednotek ve `WdrWO` s vyplněnou Statistickou poznámkou 2. Kontrola povoleného důvodu, prázdného úbytkového čísla a data. Pro každý důvod se vytvoří pevný `ITEMIZED` set a hromadným jobem se přidělí číslo a datum.
2. **Odepsání** – hromadný job na původním setu převede work order `WdrWO` → `DlWO` s použitím nakonfigurovaného oddělení.
3. **Přesun** – samostatný job mění pouze trvalou lokaci, nikoli úbytkové číslo a datum.
4. **Historie** – stavy jednotlivých fází, chyby, filtrování podle knihovny, sbírky, důvodu a data odpisu, tisk a CSV.

Aplikace kontroluje členství setu a stav jednotek před zápisem i po něm. **Neopakuje automaticky job**, jehož výsledek není jistý. Úspěch a chyby v monitoru rozlišuje zelený a červený podklad.

## Novinky ve verzi 1.1.0

- Nový odpis obsahuje pouze jednotky bez úbytkového čísla **i** data; ostatní jsou vynechány ze seznamu, důvodů, tisku, CSV a nového setu.
- Neúspěšný pokus lze ukončit, uchovat diagnostiku a pokračovat ve stejné sbírce. Volitelně lze smazat neúspěšný set v Almě po kontrole členství, úbytkových údajů a Monitor Jobs. Alma job ani jednotky se nemažou.
- Původní neúspěšný set lze znovu otevřít, bezpečně opakovat nebo převzít ruční nápravu; částečný odpis se nikdy automaticky neopakuje nad celým setem.
- Samostatné zacházení s chybami 402222 a 4022150, zachování ochrany při neznámém výsledku POST, automatické sledování stavu a stažení diagnostiky.
- Název úbytkové řady se zadává v konfiguraci stejně jako dříve; bez dalšího potvrzení. Chybný název lze opravit a neúspěšný pokus bezpečně ukončit nebo opakovat.
- Doplněné české a anglické texty nových funkcí. Původní XML šablony M18 zůstaly beze změny.

**Testovací verze pro PSB.** Plné sestavení a reálné zápisové testy v Almě zatím nebyly provedeny. Viz [vydání a testy](RELEASE-1.1.0.md).

## Role a oprávnění

Cloud App využívá oprávnění aktuálně přihlášeného uživatele Almy, ne vlastní osobní API klíč.

- **Konfigurace:** přístup ke konfigurační stránce má `General System Administrator`.
- **Job Change Physical Items Information:** Ex Libris uvádí `Repository Manager`, `Repository Administrator`, `Physical Inventory Operator` nebo `Physical Inventory Operator - Limited` s institucionálním rozsahem. **Nejde o potvrzenou minimální kombinaci pro celou aplikaci**: práce se sety a jejich metadaty může vyžadovat další oprávnění.
- **Volitelné akviziční údaje:** při zapnutí způsobu nabytí z objednávkového řádku mohou být nutná akviziční oprávnění. Ve výchozím stavu je tato funkce vypnutá.

Minimální kombinace rolí není definitivně potvrzena. V PSB byly úspěšné i neúspěšné uživatelské testy; konkrétní příčina odmítnutého spuštění jobu zůstává otevřená.

## Nastavení a použití

Nastavují se konkrétní knihovny, sbírky, cílové lokace, úbytkové řady, příslušná oddělení a povolené důvody. Počet knihoven není napevno omezen.

Datum odpisu v Historii pochází z metadat setu; pokud tam není, použije se datum vytvoření setu. Filtrování historie nevyžaduje čtení detailů jednotek.

Lokální příkazy po inicializaci Ex Libris CLI:

```sh
npm ci
npm run test:workflow
eca build
eca start
```

U staršího RC3 správce potvrdil úspěšné `eca build` i `eca start`. Verze 1.1.0 vyžaduje vlastní sestavení a provozní ověření v PSB.

[Vydání 1.1.0 a kontrolní postup](RELEASE-1.1.0.md) · [Seznam změn](CHANGELOG.md)

Podpora a hlášení chyb: https://github.com/skopeant/odpisy/issues

Licence MIT.

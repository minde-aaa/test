# GPAIS GII vadovas — procesų analizė ir testavimo bazė

Šaltinis: **GPAIS išorinio portalo naudotojo vadovas. Gamintojai ir importuotojai**, 2025-12 redakcija (240 psl.).

## Turinys aplanke

- `GPAIS_GII_processes_and_tests.html` — pagrindinis dokumentas. Atidarykite naršyklėje. Apima:
  - 79 unikalių procesų matricą (filtruojama pagal srautą / tipą).
  - 22 universalius proceso tipų šablonus (Registracija, Pildymas, Koregavimas, Suvestinė, Ataskaita, ...).
  - 6 Mermaid proceso diagramas (gyvavimo ciklas, registracija, suvestinės būsenos, met. ataskaitos būsenos, žurnalo gyvavimo ciklas, baterijų srautas 2025-08-11).
  - 310 testavimo atvejų (115 pozityvių, 65 negatyvių, 87 kraštinių, 15 leidimų, 28 integracijos).
  - Atsekamumo matricą (vadovo skyrius → testai → vadovo puslapis).
  - Rizikas ir kraštines situacijas.
  - Testavimo metodiką ir pripažinimo kriterijus.
- `test_cases.csv` — visi 310 testų UTF-8 / kabliataškis-separator. Atidaroma Excel'iu (Data → From Text → UTF-8 → Semicolon).
- `diagram_*.mmd` — atskiri Mermaid šaltiniai (redaguoti / eksportuoti per mermaid.live).

## Kaip naudoti

1. **Planavimui** — atidarykite HTML, eikite į §4 "Procesų matrica", filtruokite pagal srautą (pvz., baterijos), gausite visų to srauto procesų sąrašą su nuorodomis į vadovo puslapius.
2. **Testų rinkinio sudarymui** — §6 "Testavimo atvejai" filtruokite pagal prioritetą "Aukštas" — gausite 41 release-blocker testą; pradėkite nuo jų.
3. **Excel'io importui** — naudokite `test_cases.csv`.
4. **Atskirų schemų eksportui** — `diagram_*.mmd` failai įkeliami į mermaid.live, ten eksportuojami į SVG/PNG/PDF.

## Apimties pastabos

- Vadovas demonstruoja išorinį portalą — GII pusės procesus. AAA (Aplinkos apsaugos agentūros) pusės darbo eiga (paraiškų peržiūra, priimtų ataskaitų vertinimas) **nėra** šio dokumento apimtyje, bet yra liečiama per integracijos testus (pvz., AAA grąžina ataskaitą).
- Licencijuotos organizacijos paskyros procesai taip pat **nėra** apimtyje, bet užfiksuoti kaip integraciniai sąsajos taškai.
- API / EDI integracijos sluoksnis (jei toks egzistuoja) — neaptartas, nes vadove kalbama tik apie UI.

## Naujesnės redakcijos

Jei vadovas atnaujinamas, regeneravimo žingsniai:

1. Įdėkite naują PDF į `uploads/`.
2. Paleiskite ekstraktorių (žr. `outputs/GII_processed.json` formatą).
3. Atnaujinkite `section_map` jei pasikeitė TOC struktūra.
4. Regeneruokite HTML su tuo pačiu skriptu.

## Atsakomybė

Šis dokumentas yra **testavimo planavimo bazė**. Konkretūs UI elementai, validacijos pranešimų tekstai, API atsakymai turi būti patikrinti pagal realią sistemą prieš vykdant testus. Verslo taisyklės pateiktos vadovo interpretacija — nesutapus su realia sistema, vadovas pirmenybinis kaip teisinis šaltinis.

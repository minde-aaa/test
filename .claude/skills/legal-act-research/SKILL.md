---
name: legal-act-research
description: Research Lithuanian legal acts — find which teisės aktas regulates a given situation, identify what has changed (or is about to change), trace amendment history, locate definitions, follow cross-references, and explain how a norm has been interpreted in jurisprudencija. Trigger whenever the user asks "kas reglamentuoja X", "kuriame įstatyme yra Y", "kas keičiasi nuo [data]", "kokie naujausi pakeitimai", "kokia galiojanti redakcija", "kaip aiškinamas šis straipsnis", "kokia praktika", "find the law that regulates", "what's changing in", "trace amendments to", "what does this article mean", or pastes a citation and asks for context. Outputs a structured research note covering taikomas aktas, konkreti norma, hierarchinis kontekstas, paskutiniai ir būsimi pakeitimai, esmines jurisprudencijos kryptys, ir nuorodos į pirminius šaltinius.
---

# Legal Act Research (Teisės aktų paieška ir analizė)

This skill answers "what's the law on X?", "what does this article mean?", "what's changing?", and "where do I look it up?" — the research layer that sits before the diagnostic and drafting skills.

## When to use

Trigger on any of:

- "Kas reglamentuoja…", "kuriame teisės akte yra reguliavimas dėl…", "kur rasti normą apie…".
- "Kokia galiojanti redakcija", "ar šis straipsnis vis dar galioja", "kada įsigaliojo".
- "Kas keičiasi nuo [data]", "kokie priimti pakeitimai", "kokie laukiantys projektai".
- "Kaip aiškinama ši norma", "kokia LAT / LVAT / KT pozicija", "kokia administracinė praktika".
- A user pastes a citation (e.g., "CK 6.193 str. 2 d.") and asks anything contextual about it.
- A user describes a faktinė situacija ("klientas turi tokią problemą — ...") and wants to know what law applies.

If the user has already identified the act and norm and wants a structured change-need diagnosis, switch to `legal-act-analysis`. If they want amendment text, switch to `legal-act-amendment`.

## Inputs to gather

Confirm or ask:

1. **Užklausos tipas** — vienas iš keturių:
   - *Norminis radimas* — "kas reglamentuoja X?" (faktas → norma).
   - *Aiškinimas* — "ką reiškia / kaip taikoma ši norma?" (norma → turinys).
   - *Pakeitimų sekimas* — "kas keičiasi / pasikeitė / pasikeis?" (norma + laiko intervalas → pakeitimai).
   - *Šaltinio paieška* — "kur rasti pirminį tekstą / oficialią redakciją?" (nuoroda → šaltinis).
2. **Laiko ribos** — į kurią datą orientuotis (galiojanti šiandien, po konkretaus pakeitimo, istoriniame momente).
3. **Konteksto sritis** — civilinė, administracinė, baudžiamoji, mokesčių, darbo, viešųjų pirkimų, energetikos, kt. Tai padeda iškart parinkti reikalingą šakos kodeksą / specialųjį įstatymą.
4. **Naudotini šaltiniai** — paprastai TAR (e-tar.lt), e-seimas.lrs.lt, infolex.lt, eteismai.lt, ESTT (curia.europa.eu), EUR-Lex. Jei naudotojas turi prieigą tik prie konkrečių sistemų, pažymėkite tai išvadose.

If the user describes only a faktinė situacija be teisinių sąvokų, pirma performuluokite ją į teisinę kalbą (kvalifikuokite santykį) ir aiškiai parodykite kvalifikaciją prieš pradedant paiešką — tai dažnai yra svarbiausia atsakymo dalis.

## Method

### 1. Kvalifikacija (jei reikia)

Paverskite faktinę situaciją teisinėmis kategorijomis. Pavyzdžiui:

- "Klientas nupirko prekę internetu ir ji sugedo po 4 mėn." → vartojimo pirkimo–pardavimo sutartis → CK XXIII skyrius + Vartotojų teisių apsaugos įstatymas + ES Direktyva 2019/771.
- "Darbuotojui priklauso priemoka už viršvalandžius." → darbo santykiai → DK 144 str.
- "Įmonė norėjo dalyvauti viešajame pirkime, bet buvo pašalinta." → viešieji pirkimai → VPĮ 46 str. + administracinė procedūra.

Šis žingsnis dažnai ir yra atsakymas — kvalifikacija nustato, kur ieškoti.

### 2. Šaltinių hierarchija paieškoje

Eikite iš viršaus į apačią — neapleiskite jokio lygmens:

1. Konstitucija (jei klausimas paliečia pagrindines teises, viešąją valdžią, savivaldą).
2. Ratifikuotos tarptautinės sutartys (EŽTK, ES sutartys).
3. ES teisė — pirma reglamentai (tiesioginis taikymas), tada direktyvos (per perkėlimą).
4. Įstatymai ir kodeksai.
5. Seimo nutarimai (jei jais nustatytos taisyklės — pvz., Statutas).
6. Vyriausybės nutarimai.
7. Ministrų įsakymai ir kiti poįstatyminiai aktai.
8. Savivaldybės tarybos sprendimai (jei klausimas vietos lygmens).

Nepalikite šios paieškos vidiniame įstatymo lygmenyje — Lietuvos praktikoje labai dažnai svarbiausias reguliavimas yra Vyriausybės nutarime ar ministro įsakyme, į kurį įstatymas tik blanketiniai nukreipia.

### 3. Galiojanti redakcija

Visada nurodykite:

- TAR identifikatorius / publikavimo žymą.
- Galiojančios redakcijos data ir paskutinio pakeitimo įstatymo Nr.
- Ar ši redakcija galios ateityje (yra priimtų, bet dar neįsigaliojusių pakeitimų?).

Jei radote daugiau nei vieną normą, nurodykite, kuri lex specialis prieš kurią lex generalis ir kodėl.

### 4. Pakeitimų sekimas

Sudarykite chronologinę pakeitimų liniją:

```
Bazinė redakcija: [data, Nr.]
Pakeitimas Nr. 1: [pavadinimas, Nr., priėmimo data, įsigaliojimo data] — [trumpas turinys: kas keista]
Pakeitimas Nr. 2: …
Priimti, bet dar neįsigalioję: …
Projektai (Seimas svarsto): …
```

Atskirai išskirkite:

- Kas pasikeitė per pastaruosius 12 mėn. (ir konkretus turinys, ne tik faktas).
- Kas įsigalios per ateinančius 12 mėn.
- Kas šiuo metu svarstoma (e-seimo projektų registras).

### 5. Aiškinimas — jurisprudencija

Kai klausimas yra "ką reiškia", visada pridėkite:

- Konstitucinio Teismo doktrina (jei normą KT nagrinėjo).
- LAT / LVAT pozicijos kryptys — pateikite 2–3 reikšmingiausių bylų santraukas (numeris, data, esmė).
- ESTT sprendimai (jei norma kyla iš ES teisės).
- Mokslinė doktrina / vadovėliai — tik kai jurisprudencija nepakankama.

Aiškinimą struktūruokite: gramatinis → sisteminis → istorinis → teleologinis → konstitucinis. Nurodykite, kuris aiškinimo metodas duoda kurį rezultatą, ir kuri kryptis yra dominuojanti praktikoje.

### 6. Kryžminės nuorodos

Sudarykite "susijusių normų" žemėlapį:

- Į kurias kitas akto vidaus normas norma nukreipia.
- Į kurias kitų aktų normas norma nukreipia.
- Kurios normos nukreipia į šią normą (atvirkštinė paieška — dažnai praleidžiama, bet kritiškai svarbi keičiant normą).

## Output format

Struktūra priklauso nuo užklausos tipo. Visi šablonai prasideda metaduomenų bloku.

### Šablonas — Norminis radimas

```
# Teisės aktų paieška: [klausimo formuluotė]

## Kvalifikacija
[Kaip suprantamas klausimas teisine kalba — viena pastraipa.]

## Taikomi teisės aktai

### Pagrindinis aktas
[Pavadinimas, Nr., galiojanti redakcija]
Konkrečios normos:
- [straipsnis] — [trumpas turinys]

### Susiję aktai
- [aukštesnės galios — Konstitucija / ES teisė / tarptautinės sutartys]
- [poįstatyminiai aktai, įgyvendinantys pagrindinį]
- [specialieji įstatymai, jei taikomas lex specialis]

## Esminės nuostatos
[2–4 svarbiausios normos, cituotos arba perfrazuotos su nuoroda.]

## Pastabos
- Lex specialis / generalis hierarchija šiame klausime.
- Jurisprudencijos kryptis (jei klausimas turi praktikoje sutiriamą).
- Atvirieji klausimai, kuriems reikia papildomos informacijos.
```

### Šablonas — Pakeitimų sekimas

```
# Pakeitimų suvestinė: [aktas / straipsnis]

## Galiojanti redakcija
[Tekstas arba nuoroda + data]

## Pakeitimų chronologija
| Data | Aktas | Kas pakeista | Įsigaliojimo data |
|------|-------|--------------|-------------------|
| ...  | ...   | ...          | ...               |

## Pastaruoju metu (≤12 mėn.)
[Konkretūs turinio pokyčiai, ne tik datos.]

## Priimti, bet dar neįsigalioję
[Su tiksliomis įsigaliojimo datomis.]

## Svarstomi projektai
[Iš e-seimo / Vyriausybės darbotvarkės.]

## Poveikis praktikai
[Trumpas vertinimas — kas iš tikrųjų keičiasi adresatams.]
```

### Šablonas — Aiškinimas

```
# Normos aiškinimas: [straipsnio nuoroda]

## Normos tekstas (galiojanti redakcija)
[Pilnas tekstas su nuoroda.]

## Aiškinimo elementai
- Gramatinis: [...]
- Sisteminis (kaip dera su kitomis akto ir susijusių aktų normomis): [...]
- Istorinis (kaip norma atsirado, kokia buvo prieš tai): [...]
- Teleologinis (kokio tikslo siekiama): [...]
- Konstitucinis (KT doktrina, jei taikoma): [...]

## Jurisprudencija
- KT: [bylos, esmė]
- LAT: [bylos, esmė]
- LVAT: [bylos, esmė]
- ESTT: [bylos, esmė]

## Dominuojanti praktika
[1–2 pastraipos: kokia yra vyraujanti aiškinimo kryptis ir kodėl.]

## Atviri klausimai
[Ginčytinos situacijos, kur praktika nesutaria arba dar nesusiformavusi.]
```

### Šablonas — Šaltinio paieška

```
# Šaltinio nuoroda: [aktas / norma]

- Oficialus publikavimas: TAR [identifikatorius, data]
- Galiojanti redakcija: [data, paskutinio pakeitimo įstatymo Nr.]
- Tiesioginė nuoroda: [URL į e-tar.lt arba e-seimas.lrs.lt]
- ES šaltinis (jei taikoma): [EUR-Lex CELEX, URL]
- Susijusi jurisprudencija: [pagrindinės bylos su nuorodomis į eteismai.lt arba curia.europa.eu]
```

## Quality checks

- Kiekvienas nurodytas aktas turi konkrečią redakcijos datą — ne tik pavadinimą.
- Kiekvienas jurisprudencijos teiginys turi bylos numerį ir datą; "pagal LAT praktiką" be bylos = neleistina.
- Pakeitimų suvestinė atskiria priimtus / įsigaliojusius / svarstomus — nesumaišykite.
- Kvalifikacija (jei darėte) aiškiai pažymėta kaip atskiras žingsnis prieš normų sąrašą.
- Patikrinta, ar nėra naujesnės redakcijos, kurios "neretai matosi" kažkurioje sistemoje, bet jau pakeista.
- Jei naudotojas neturi prieigos prie tam tikrų sistemų — nurodykite alternatyvius viešus šaltinius.

## Atvejai, kai reikia ypatingo atsargumo

- **ES teisės klausimai** — patikrinkite ne tik direktyvos / reglamento turinį, bet ir ESTT sprendimus, kurie keičia aiškinimą.
- **Mokesčių teisės klausimai** — labai dažnai svarbiausios normos yra VMI komentaruose ir konsultacijose, ne pačiame įstatyme. Pažymėkite, kad šie šaltiniai nėra teisės aktai, bet de facto yra autoritetingi.
- **Darbo, vartojimo, asmens duomenų klausimai** — beveik visada egzistuoja ES dimensija, neapsiribokite vidaus teise.
- **Klausimai, kuriuose perėjimas tarp redakcijų** — vartotojui dažnai svarbu, kokia redakcija galiojo veiksmų atlikimo metu, ne dabar. Atskirkite "teisės akto galiojimą laike" nuo "galiojančios redakcijos".

## Anti-patterns

Avoid:

- "Reikėtų pasižiūrėti Civilinį kodeksą" — visada nurodykite konkretų straipsnį.
- Citavimo iš atminties — Lietuvos teisės aktai dažnai keičiami, geriau atskirti "remiantis galiojančia redakcija" nuo "remiantis atmintimi" ir aiškiai pažymėti, kai informacija turi būti dar kartą patikrinta TAR.
- "Pagal Konstitucinį Teismą" be bylos numerio.
- "Šis straipsnis aiškinamas plačiai" be bent vieno bylos pavyzdžio.
- "Pakeitimas yra svarbus" be konkretaus turinio paaiškinimo.
- ES direktyvos minėjimo be CELEX numerio ir straipsnio.

## Examples

**Pavyzdys 1 — norminis radimas:**

Klausimas: "Klientui internetu nupirkta prekė sugedo po 4 mėn., kaip atgauti pinigus?"

Atsakymas (santrumpa):

- Kvalifikacija: vartojimo pirkimo–pardavimo sutartis, sudaryta nuotoliniu būdu.
- Pagrindiniai aktai: CK 6.350–6.370 str. (vartotojo teisės), Vartotojų teisių apsaugos įstatymas (VTAĮ), ES Direktyva 2019/771 dėl tam tikrų prekių pirkimo–pardavimo sutarčių aspektų.
- Esminės normos: CK 6.363 str. (prekės kokybės garantija — 2 m. terminas), CK 6.364 str. (vartotojo teisės netinkamos kokybės atveju), VTAĮ 22 str. (ginčų sprendimas).
- Jurisprudencija: LAT 2022 m. byla [pateikiama nuoroda] — dėl pareigos įrodyti trūkumo egzistavimą perdavimo metu.
- Atviri klausimai: ar prekė turi paslėptą trūkumą, kuris egzistavo perdavimo metu (CK 6.327 str. prezumpcija per pirmus 6 mėn.).

**Pavyzdys 2 — pakeitimų sekimas:**

Klausimas: "Kas keičiasi DK nuo 2026 m. liepos?"

Atsakymas (santrumpa):

- Galiojanti redakcija: [data, Nr.].
- Priimtas pakeitimo įstatymas Nr. [...] keičia DK 52, 117, 144 str.
- Konkrečiai: 52 str. — nuotolinio darbo nuostatos plečiamos; 117 str. — apmokėjimo už viršvalandžius koeficientai keičiami; 144 str. — papildoma poilsio laiko nuostata.
- Įsigalioja 2026-07-01.
- Įgyvendinamieji aktai: SADM įsakymas dėl [...] — projektas svarstomas.
- Praktinis poveikis: darbdaviams reikės atnaujinti darbo sutarčių formas ir vidaus tvarkos taisykles iki įsigaliojimo datos.

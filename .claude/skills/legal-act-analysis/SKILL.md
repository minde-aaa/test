---
name: legal-act-analysis
description: Analyze a Lithuanian legal act (teisės aktas) to identify what needs to change and why. Use whenever the user references a Lithuanian įstatymas, kodeksas, Vyriausybės nutarimas, ministro įsakymas, poįstatyminis aktas, or any "teisės aktas", or asks "kas keisis", "ką reikia keisti", "kokie pakeitimai reikalingi", "ar šis straipsnis atitinka", "kokios spragos", "ar nėra prieštaravimų". Also trigger when the user pastes a citation like "LR CK 6.193 str.", "ATPK 425 str.", "VAĮ 8 str. 3 d.", or asks for a gap, conflict, EU-law conformity, or constitutionality review. Produces a structured change-need report with article-level findings, legal basis, risk rating, and recommended amendment type (pakeitimas / papildymas / pripažinimas netekusiu galios / nauja redakcija).
---

# Legal Act Analysis (Teisės akto analizė)

This skill turns a request like "peržiūrėk šį įstatymą" or "ką reikėtų keisti CK 6 knygoje" into a structured, lawyer-grade change-need report. Use it as the diagnostic step **before** drafting any amendment.

## When to use

Trigger on any of:

- A user shares a Lithuanian teisės aktas (or excerpt) and asks what is wrong / missing / outdated.
- A user asks about compliance with the Constitution, ES teisė (acquis), tarptautinės sutartys, Konstitucinio Teismo jurisprudencija, or higher-ranking acts.
- A user reports a practical problem ("ši norma neveikia", "yra dvi prieštaraujančios nuostatos") and wants a legal diagnosis.
- A user asks "ar reikia keisti?" / "ar pakanka poįstatyminio akto?" — i.e., whether a change is needed and at what hierarchy level.

If the user is already past diagnosis and wants the actual draft, switch to `legal-act-amendment` or `legal-act-drafting`.

## Inputs to gather

Before writing the analysis, confirm or ask:

1. **Aktas ir redakcija** — exact title, numeris, priėmimo data, galiojanti redakcija (link to TAR or e-seimas if possible). Ambiguity here ruins everything downstream.
2. **Probleminis turinys** — which straipsniai / dalys / punktai are in scope. Default to the whole act only if the user explicitly says so.
3. **Tikslas** — why are we looking at this? Implementing an ES direktyva, taisant Konstitucinio Teismo nutarimu pripažintą antikonstitucinę nuostatą, šalinant praktines problemas, derinant su nauju aukštesnės galios aktu, ar politinė iniciatyva.
4. **Apribojimai** — terminai (pvz., direktyvos perkėlimo terminas), draudžiamos kryptys, jau priimti politiniai sprendimai.

If the user has not provided redakcijos datą, flag it explicitly — analysing the wrong redakcija is a category-one error.

## Method

Work in this order. Do not skip steps; legal analysis without the hierarchy check is unreliable.

### 1. Hierarchy and basis (teisinis pagrindas)

Identify where the act sits: Konstitucija → konstituciniai įstatymai → ratifikuotos tarptautinės sutartys / ES teisė → įstatymai ir kodeksai → Seimo nutarimai → Respublikos Prezidento dekretai → Vyriausybės nutarimai → ministrų įsakymai → kiti poįstatyminiai aktai. Note who has competence to amend it. This determines whether the answer is "keisti įstatymą" or "užtenka pakeisti įgyvendinamąjį aktą".

### 2. Issue classification

For each finding, classify into one of:

- **Konstitucingumo problema** — possible conflict with Konstitucija or KT jurisprudencija.
- **ES teisės neatitiktis** — directive not transposed, regulation contradicted, CJEU sprendimo neatitiktis.
- **Hierarchinis prieštaravimas** — conflict with higher-ranking domestic act.
- **Vidinis prieštaravimas** — conflict between norms of the same act (intra-act).
- **Teisinis vakuumas / spraga** — situation not regulated though it should be.
- **Pasenusi norma** — refers to repealed acts, defunct institutions, obsolete terminology.
- **Neaiškumas / dviprasmybė** — ambiguous wording producing diverging practice.
- **Įgyvendinimo kliūtis** — norm is clear but unworkable in practice; needs procedural rule.
- **Lingvistinė / techninė klaida** — typos, wrong cross-references, mistaken straipsnio numeracija.

Each finding gets exactly one primary classification (you may note secondary ones).

### 3. Evidence

For every finding, cite:

- Tikslią straipsnio / dalies / punkto nuorodą.
- Aukštesnės galios normą arba KT / LAT / LVAT / ESTT sprendimą, kuriuo grindžiamas teiginys.
- Praktinį pavyzdį, jei yra (byla, ginčas, valstybės kontrolės išvada).

Never assert "this conflicts with EU law" without naming the directive / regulation / article.

### 4. Recommended action

For each finding, propose exactly one of:

- **Pakeitimas** — esamo straipsnio teksto redagavimas.
- **Papildymas** — naujo straipsnio / dalies / punkto įrašymas.
- **Pripažinimas netekusiu galios** — normos pašalinimas.
- **Nauja redakcija** — visas straipsnis (ar aktas) išdėstomas nauja redakcija, kai pakeitimų apimtis viršija ~50 %.
- **Žemesnio lygio akto pakeitimas** — pakanka poįstatyminio akto, įstatymo keisti nereikia.
- **Nereikia keisti** — problemą galima išspręsti aiškinimu / praktika; pažymėti, kodėl.

### 5. Risk rating

Assign each finding a rating:

- **Aukštas** — egzistuoja realus teisinis ginčas, KT bylos rizika, ES pažeidimo procedūros rizika, terminas baigiasi < 6 mėn.
- **Vidutinis** — sisteminis trūkumas, bet be skubaus termino.
- **Žemas** — kosmetinis / techninis taisymas.

## Output format

Always produce the report in this structure. Use prose inside each section; lists only where they materially aid scanning.

```
# Teisės akto analizė: [Pilnas pavadinimas, Nr., redakcija]

## 1. Santrauka
2–4 sakiniai: ką tikrinome, kiek radinių, koks bendras vertinimas, ar reikia įstatyminio lygmens įsikišimo.

## 2. Tirtos nuostatos ir kontekstas
Apimtis, tikslas, pagrindiniai aukštesnės galios šaltiniai (Konstitucija, ES direktyvos, kt.), KT/LAT/LVAT/ESTT jurisprudencija, į kurią remiamasi.

## 3. Radiniai
Kiekvienas radinys atskirai:

### Radinys 3.1 — [trumpas pavadinimas]
- Nuoroda: [straipsnis, dalis, punktas]
- Klasifikacija: [iš §2 sąrašo]
- Faktinė situacija ir teisinis pagrindas: [proza, su tiksliomis citatomis]
- Rizikos vertinimas: [Aukštas / Vidutinis / Žemas] — [trumpas pagrindimas]
- Rekomenduojamas veiksmas: [iš §4 sąrašo] — [kodėl būtent šis]

(pakartoti kiekvienam radiniui)

## 4. Bendros išvados ir rekomendacijos
Ar reikia rengti pakeitimo įstatymą, kurio lygio aktą keisti, prioriteto eilė, terminai (ypač ES perkėlimo).

## 5. Atvirieji klausimai
Ko trūksta išsamiam vertinimui (papildomi duomenys, politinis sprendimas, derinimas su konkrečia institucija).
```

## Quality checks before delivering

Run through this list — do not skip:

- Every "prieštarauja" / "neatitinka" teiginys turi konkrečią citatą.
- Kiekvienas radinys turi rekomenduojamą veiksmą ir rizikos vertinimą.
- Patikrinkite, ar nesiūloma keisti įstatymo tada, kai pakaktų poįstatyminio akto (ir atvirkščiai).
- Jei ES teisė įvardyta — nurodytas ir direktyvos / reglamento numeris, straipsnis, perkėlimo terminas.
- Jei remiamasi KT/LAT/LVAT/ESTT byla — tiksli bylos nuoroda (numeris, data).
- Nesilieja keli skirtingi radiniai į vieną — vienas radinys = viena problema.

## Tone and language

- Pagal nutylėjimą rašykite lietuviškai, vartokite oficialų teisinį stilių, vengite tariamosios nuosakos ("turėtų būti", "galima būtų") tose vietose, kur reikia kategoriškos išvados.
- Vengite tuščių frazių ("svarbu pažymėti, kad…"), pereikite tiesiai prie teisinės esmės.
- Jei vartotojas rašo angliškai — atsakykite angliškai, bet teisės akto pavadinimus, straipsnius ir terminus palikite originalo kalba su trumpu paaiškinimu skliausteliuose.

## Anti-patterns

Avoid:

- Bendrų teiginių be straipsnio nuorodos.
- Politinio vertinimo, kai vartotojas prašė teisinio.
- "Reikėtų peržiūrėti visą skyrių" — visada nurodykite konkrečias normas.
- Amendment'o teksto rašymo — tai yra `legal-act-amendment` skill'o darbas; čia tik diagnozė.

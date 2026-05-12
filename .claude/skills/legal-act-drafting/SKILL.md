---
name: legal-act-drafting
description: Draft a new Lithuanian legal act from scratch — įstatymas, kodeksas, Vyriausybės nutarimas, ministro įsakymas, savivaldybės tarybos sprendimas, ar bet koks kitas teisės aktas. Trigger when the user says "parenk įstatymo projektą", "surašyk nutarimą", "reikia naujo įsakymo", "parašyk reglamentą", "draft a new law", or describes a policy goal that needs to be turned into normative text. Distinct from legal-act-amendment, which modifies existing acts. Produces a complete projektas with antraštė, preambulė (kur reikalinga), bendrosios nuostatos, dalykinis reguliavimas, baigiamosios nuostatos, įsigaliojimas, ir aiškinamasis raštas, laikantis Teisėkūros pagrindų įstatymo ir Teisės aktų projektų rengimo rekomendacijų.
---

# New Legal Act Drafting (Naujo teisės akto rengimas)

This skill is for creating a teisės aktas from a blank page. If the user wants to modify an existing act, use `legal-act-amendment` instead.

## When to use

Trigger when:

- The user describes a policy goal and asks for a normative draft ("reikia įstatymo, kuris reguliuotų X").
- The user names a specific instrument to be created ("Vyriausybės nutarimas dėl…", "ministro įsakymas, kuriuo tvirtinama tvarka…").
- The user provides preparatory material (Strateginis veiklos planas, Vyriausybės programos punktas, ES direktyva, kuri turi būti perkelta) and asks for the act itself.

## Pre-drafting questions

Before writing a single line, confirm:

1. **Akto rūšis ir lygmuo** — įstatymas, kodeksas, Seimo nutarimas, Vyriausybės nutarimas, ministro įsakymas, savivaldybės tarybos sprendimas, kt. This determines competence, procedure, and formatting.
2. **Reguliavimo dalykas ir tikslas** — vienu sakiniu: "Šio įstatymo tikslas yra…".
3. **Subjektai** — kam taikoma (fiziniai asmenys, juridiniai asmenys, valstybės institucijos, savivaldybės).
4. **Hierarchinis pagrindas** — kokia Konstitucijos nuostata, įstatymo įgaliojimas (jei poįstatyminis aktas), ES direktyva ar reglamentas, tarptautinė sutartis grindžia projektą.
5. **Sąsajos** — kokius galiojančius aktus reikės atitinkamai pakeisti ar pripažinti netekusiais galios (paketo logika).
6. **Įsigaliojimas ir vacatio legis** — kada turi įsigalioti, ar reikia įgyvendinamųjų aktų rengimo termino.
7. **Poveikio vertinimas** — ar reikalingas teisinio reguliavimo poveikio vertinimas (paprastai taip, jei kuriama nauja pareiga ar suvaržymas — žr. `legal-act-impact-assessment`).

If the user is unsure on (1), recommend the lowest hierarchical level that has competence — Konstitucinio Teismo praktika nuosekliai pasisako, kad esminiai visuomeninių santykių reguliavimo elementai turi būti įstatyme, o ne poįstatyminiame akte. Jei naujai nustatomos asmenų pareigos ar ribojamos teisės — paprastai reikia įstatymo.

## Universal act structure

Use this hierarchical structure. Adjust depth to the act's size — small ministro įsakymas may have only a Bendrosios nuostatos skyrius and 5–10 punktų, while įstatymas almost always has Bendrųjų, dalykinių ir baigiamųjų nuostatų skyrius.

```
ANTRAŠTĖ (centruota, didžiosiomis):
LIETUVOS RESPUBLIKOS
[REGULIAVIMO DALYKAS]
ĮSTATYMAS

Data, Nr. (paliekami priėmimo metu)
Vieta (Vilnius)

PREAMBULĖ (tik tam tikriems aktams — Seimo nutarimai, ratifikavimo įstatymai, deklaratyviai svarbūs aktai)

I SKYRIUS
BENDROSIOS NUOSTATOS

1 straipsnis. Įstatymo paskirtis
1 straipsnis. Įstatymo tikslas
2 straipsnis. Pagrindinės šio įstatymo sąvokos
3 straipsnis. Įstatymo taikymas

II SKYRIUS
[REGULIAVIMO DALYKO POSKYRIS]

X straipsnis. [Pavadinimas]
1. […]
2. […]

III SKYRIUS
[REGULIAVIMO DALYKO POSKYRIS]

[ir t. t.]

PASKUTINIS SKYRIUS
BAIGIAMOSIOS NUOSTATOS

N straipsnis. Atsakomybė už šio įstatymo pažeidimus
N+1 straipsnis. Įstatymo įsigaliojimas, taikymas ir įgyvendinimas

PASIRAŠO:
Respublikos Prezidentas
(parašas)
```

## Drafting rules — generic

### Sąvokų straipsnis

Apibrėžkite tik tas sąvokas, kurios:

- vartojamos akte daugiau nei vieną kartą;
- neatitinka bendrinės reikšmės arba reikalauja siauresnio teisinio konteksto;
- nėra jau apibrėžtos aukštesnio lygio akte (jei yra — pateikite nuorodą, neapibrėžkite iš naujo).

Pateikimo tvarka — abėcėlinė. Apibrėžimo formulė: "X — [genus proximum], [differentia specifica]." Vengite cikliškumo (apibrėžimas per save patį) ir referencijos į žemesnio lygio aktą.

### Norma — formuluotės reikalavimai

- Viena norma — viena taisyklė. Kelis savarankiškus elgesio modelius skaidykite į atskiras dalis ar punktus.
- Vartokite veikiamąją rūšį ir esamąjį laiką: "Asmuo, kuris …, privalo …", ne "Yra reikalaujama, kad …".
- Aiškiai įvardykite hipotezę (kada taikoma), dispoziciją (kas privalo / draudžiama / leidžiama) ir sankciją (jei normos pobūdis to reikalauja — paprastai atskirame straipsnyje).
- Vengite vertinamųjų sąvokų be aiškinamųjų kriterijų ("svarbus", "reikšmingas", "ypatingas") — Konstitucinis Teismas reikalauja, kad teisės normos būtų aiškios ir nuspėjamos.
- Nevartokite "ir kt.", "ir pan.", "kitos panašios" — sąrašai privalo būti baigtiniai arba aiškiai pažymėti kaip nebaigtiniai standartine formuluote "įskaitant, bet neapsiribojant".

### Kompetencijos paskirstymas

Jei aktas paveda institucijoms priimti įgyvendinamuosius aktus, kiekvienas pavedimas turi būti:

- adresuotas konkrečiai institucijai (Vyriausybei, ministrui, savivaldybės tarybai);
- apibrėžtas dalykiškai ("nustato tvarką, kuria…");
- apribotas materialiai (negali peržengti įstatymo nustatytų ribų).

### Atsakomybės straipsnis

Pateikite tipinę formuluotę: "Asmenys, pažeidę šio įstatymo reikalavimus, atsako Lietuvos Respublikos įstatymų nustatyta tvarka." Konkrečių sankcijų akto viduje neformuluokite, jei jos jau yra ANK, BK, ar specialiame įstatyme.

### Įsigaliojimas

Trumpa schema:

```
N straipsnis. Įstatymo įsigaliojimas, taikymas ir įgyvendinimas
1. Šis įstatymas, išskyrus šio straipsnio 3 dalį, įsigalioja [data].
2. [Pereinamosios nuostatos.]
3. Lietuvos Respublikos Vyriausybė ar jos įgaliota institucija iki [data] priima šio įstatymo įgyvendinamuosius teisės aktus.
```

3 dalis (įgyvendinamųjų aktų pavedimas) paprastai turi įsigalioti anksčiau už likusią dalį, kad iki įstatymo įsigaliojimo dienos jau galiotų lydintieji poįstatyminiai aktai.

## Specifika pagal akto rūšį

### Įstatymas / kodeksas

- Privalo turėti straipsnius (ne punktus pirmu lygiu).
- Sąvokų straipsnis — beveik visada.
- Atsakomybės ir įsigaliojimo straipsniai — visada.
- Jei perkeliama ES direktyva — baigiamuosiuose straipsniuose pateikiama formuluotė: "Šiuo įstatymu įgyvendinamas Europos Parlamento ir Tarybos … [direktyvos pavadinimas, Nr.]" (su tikslia direktyvos identifikacija).

### Vyriausybės nutarimas

- Privalomas teisinis pagrindas preambulėje arba pirmame punkte: "Vadovaudamasi [konkretaus įstatymo straipsniu], Lietuvos Respublikos Vyriausybė nutaria:".
- Struktūra — punktais (1., 2., 2.1., 2.2., …), be straipsnių ir skyrių.
- Dažna struktūra: 1. patvirtinti pridedamą [Aprašą / Tvarką]; 2. pavesti institucijai…; 3. nustatyti įsigaliojimo datą; 4. pripažinti netekusiu galios senesnį nutarimą.
- Patvirtinami dokumentai (Aprašas, Tvarka, Taisyklės) pridedami atskirai ir turi savo punktinę struktūrą.

### Ministro įsakymas

- Pagrindas: "Vadovaudamasis [įstatymo / Vyriausybės nutarimo nuostata]". Be šio pagrindo įsakymas neturi teisinio pagrindo.
- Struktūra — punktais.
- Tvirtinamus dokumentus formuluokite atskirais punktais: "T v i r t i n u: 1.1. [Aprašą]; 1.2. [Formą]."

### Savivaldybės tarybos sprendimas

- Pagrindas: Vietos savivaldos įstatymo konkretus straipsnis, suteikiantis kompetenciją.
- Tvirtinami vietos lygmens reguliavimo dokumentai (Taisyklės, Tvarkos aprašas).
- Privaloma patikrinti, ar nuostatos neviršija savivaldybės kompetencijos ribų.

## Output format

Deliver in this order:

1. **Projekto tekstas** — visa apimtimi, gatavas pateikti į TAIS / e-Seimą / institucijos derinimo sistemą.
2. **Lydinčiųjų aktų sąrašas** — kuriuos galiojančius aktus reikia pakeisti ar pripažinti netekusiais galios kartu su šiuo aktu (žr. `legal-act-amendment`).
3. **Aiškinamojo rašto skeletas** — 15 standartinių punktų, užpildytų ten, kur informacijos pakanka, ir su žyma "Pateikiama atskirai" / "Netaikoma" kituose.
4. **Pastabos rengėjui** — atvirieji klausimai, sprendimo reikalaujančios politinės alternatyvos, rizikos.

## Quality checks

- Ar visos akto nuostatos telpa į akto rūšies kompetenciją (jei poįstatyminis — neperžengia įstatymo ribų)?
- Ar nėra dubliuojami galiojančiose nuostatose esantys teisiniai institutai?
- Ar visos nuorodos į kitus aktus tikrinamos pagal galiojančias redakcijas?
- Ar atsakomybė, įsigaliojimas, pereinamosios nuostatos suprojektuoti?
- Ar projektas atitinka valstybinės kalbos reikalavimus (VLKK)?
- Ar yra ES teisės atitiktis (jei taikoma)?

## Anti-patterns

Avoid:

- Politinių deklaracijų operatyviniame tekste ("Šiuo įstatymu siekiama stiprinti …" — tinka aiškinamajame rašte, ne 1 straipsnyje, nebent rašoma "tikslas").
- Sąvokų, kurios niekur kitur akte nebevartojamos.
- "Tinkamų", "deramų", "objektyvių" be apibrėžimo.
- Sankcijų formuluočių dubliavimo, jei jos jau yra ANK ar BK.
- Tuščio "Vyriausybė nustato tvarką" be jokio dalykinio rėmo — toks įgaliojimas Konstitucinio Teismo praktikoje gali būti pripažintas ydingu.

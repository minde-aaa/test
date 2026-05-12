---
name: legal-act-impact-assessment
description: Produce a Lithuanian numatomo teisinio reguliavimo poveikio vertinimas (TRPV / regulatory impact assessment) for a draft įstatymas, Vyriausybės nutarimas, or other teisės aktas. Trigger when the user says "parenk poveikio vertinimą", "TRPV", "regulatory impact", "kokia bus įtaka verslui", "fiskalinis poveikis", "korupcijos rizikos vertinimas", "antikorupcinis vertinimas", or attaches a projektas and asks what its effects will be. Covers ekonominis, socialinis, administracinės naštos, konkurencijos, korupcijos prevencijos, aplinkos, ir ES teisės atitikties poveikiai pagal Vyriausybės nutarimu patvirtintos TRPV metodikos struktūrą.
---

# Regulatory Impact Assessment (Numatomo teisinio reguliavimo poveikio vertinimas)

Use this skill to produce or review a TRPV document. It can also generate an antikorupcinio vertinimo pažymą as a stand-alone artefact if the user only needs that part.

## Scope

This skill produces:

1. **Pilnas TRPV** — multi-area assessment for substantive įstatymo / nutarimo projektus.
2. **Sutrumpintas TRPV** — for projektus su nedidelėmis pasekmėmis (small scope, technical changes).
3. **Antikorupcinis vertinimas** — atskira pažyma pagal Korupcijos prevencijos įstatymą.
4. **Administracinės naštos vertinimas** — atskira pažyma, jei pagrindinis poveikis yra naujos pareigos asmenims.

## When pilnas TRPV is required

Lithuanian practice expects pilną TRPV when the projektas:

- Nustato naujas pareigas / suvaržymus fiziniams ar juridiniams asmenims.
- Daro reikšmingą finansinį poveikį biudžetui (paprastai > 3 mln. Eur per metus, nors slenkstis priklauso nuo sektoriaus).
- Veikia konkurenciją rinkoje.
- Yra horizontalaus pobūdžio (paveikia daugelį sektorių).
- Perkelia ES direktyvą su gold-plating požymiais.

For purely technical pakeitimai (terminologijos vienodinimas, nuorodos atnaujinimas, mirusių nuostatų išvalymas), sutrumpintas TRPV is sufficient — flag this to the user before doing the full assessment.

## Required inputs

Before writing, gather:

1. **Projekto tekstas** — pageidautina, jau parengtas (kitaip vertinama abstrakcija).
2. **Politikos tikslas ir problemos aprašymas** — be šių dviejų elementų TRPV neturi į ką lygintis.
3. **Status quo aprašymas** — kaip santykiai reguliuojami šiandien, kokia praktika.
4. **Alternatyvos** — bent dvi (status quo + siūloma); idealu — trys (status quo + dvi reguliavimo alternatyvos).
5. **Suinteresuotų subjektų sąrašas** — kas paveikiami, kiek asmenų, koks intensyvumas.
6. **Duomenys** — statistika, ankstesnių panašių reguliavimų patirtis, kitų ES valstybių praktika, kur prieinama.

If the user has only a policy idea without a draft, do the assessment based on the policy description but flag explicitly that without normatyvinio teksto kai kurie vertinimai liks preliminarūs.

## TRPV structure

Use this canonical structure. Subsections that do not apply — pažymėkite "Netaikoma" ir trumpai paaiškinkite, kodėl.

```
NUMATOMO TEISINIO REGULIAVIMO POVEIKIO VERTINIMO PAŽYMA

DĖL [PROJEKTO PAVADINIMAS]

1. PROBLEMA
1.1. Problemos esmė ir mastas.
1.2. Priežastys, dėl kurių problema atsirado ir negali būti išspręsta esamomis priemonėmis.
1.3. Suinteresuoti subjektai ir jų pozicijos (jei jau atliktos konsultacijos).

2. TIKSLAS IR UŽDAVINIAI
2.1. Politikos tikslas (vienu sakiniu).
2.2. Operatyviniai uždaviniai (matuojami).
2.3. Sėkmės kriterijai (kaip atpažinsime, kad tikslas pasiektas).

3. ALTERNATYVOS
3.1. Status quo (jokio veiksmo).
3.2. Alternatyva A — [aprašymas].
3.3. Alternatyva B — [aprašymas, paprastai pasirinkta].
3.4. Atmestos alternatyvos ir atmetimo priežastys.

4. POVEIKIO VERTINIMAS PAGAL SRITIS
Kiekvienai alternatyvai (arba bent pasirinktai) — užpildyti:

4.1. Ekonominis poveikis
- Bendras BVP / sektoriaus indėlis.
- Įmonių sąnaudos (vienkartinės ir kasmetinės).
- Vartotojų kainų poveikis.
- Inovacijų ir konkurencingumo poveikis.

4.2. Poveikis valstybės finansams
- Biudžeto pajamos (mokesčių, rinkliavų pokyčiai).
- Biudžeto išlaidos (administravimas, IT sistemos, kontrolė).
- ES paramos lėšų panaudojimas, jei aktualu.
- Trumpalaikis (1–3 m.) ir vidutinio laikotarpio (4–10 m.) poveikis.

4.3. Socialinis poveikis
- Užimtumas.
- Pažeidžiamos grupės.
- Lygios galimybės (lyties, amžiaus, negalios aspektai).
- Sveikata ir saugumas.

4.4. Administracinė našta
- Naujos pareigos (pranešimo, registravimo, atestavimo).
- Vertinimas pagal Standartinio sąnaudų modelio (SCM) metodiką, kur taikoma.
- Bendra papildoma administracinė našta (Eur per metus).

4.5. Poveikis konkurencijai
- Patekimo į rinką sąlygos.
- Konkurencinis neutralumas (ar nesudaromos sąlygos vieniems rinkos dalyviams kitų sąskaita).
- Konkurencijos tarybos rekomendacijų taikymas.

4.6. Poveikis aplinkai
- Tiesioginis ir netiesioginis poveikis.
- Klimato kaitos (ŠESD emisijų) aspektas.

4.7. Poveikis korupcijos rizikai
- Diskrecijos suteikimas valstybės pareigūnams.
- Skaidrumo užtikrinimas.
- Kontrolės mechanizmai.

4.8. Poveikis viešajam administravimui
- Funkcijų paskirstymas tarp institucijų.
- IT sistemų pokyčiai.
- Personalo poreikis.

4.9. ES teisės atitiktis
- Direktyvos / reglamento, kurie perkeliami, sąrašas.
- Gold-plating požymiai (jei yra — pagrindimas).
- ESTT jurisprudencija.

5. ĮGYVENDINIMO IR STEBĖSENOS PLANAS
5.1. Įgyvendinamieji teisės aktai.
5.2. Atsakingos institucijos.
5.3. Stebėsenos rodikliai ir periodiškumas.
5.4. Numatomas ex post vertinimas (po kiek metų).

6. REKOMENDUOJAMA ALTERNATYVA IR PAGRINDIMAS
Trumpai — kuri alternatyva siūloma ir kodėl, su nuoroda į pagrindinius §4 radinius.

7. KONSULTACIJOS
Atliktos / numatomos viešosios konsultacijos, suinteresuotų grupių pozicijos, kaip atsižvelgta.

8. ŠALTINIAI IR DUOMENYS
Statistikos šaltiniai, tyrimai, kitų valstybių praktika, kuria remtasi.
```

## Antikorupcinio vertinimo specifika

Jei rengiama tik antikorupcinio vertinimo pažyma (pagal Korupcijos prevencijos įstatymą), išskirkite ir įvertinkite:

- Diskrecijos ribos ir aiškumas.
- Sprendimų priėmimo skaidrumas (motyvuojamosios dalies reikalavimas, viešumas).
- Apskundimo mechanizmas.
- Interesų konfliktų reglamentavimas.
- Kontrolės dažnumas ir nuspėjamumas.
- Sankcijų adekvatumas.

Pateikite išvadas su rizikos lygiu (didelė / vidutinė / maža) ir konkrečias rekomendacijas projekto tekstui.

## Administracinės naštos kiekybinio vertinimo metodas

Use the Standard Cost Model (SCM) approach when quantification is needed:

```
Administracinės naštos kaina = Tarifas × Laikas × Dažnumas × Subjektų skaičius
```

- **Tarifas** — vidutinis darbo užmokestis pagal veiklos pobūdį (oficialūs Statistikos departamento duomenys).
- **Laikas** — valandų, reikalingų vienam veiksmui atlikti.
- **Dažnumas** — kiek kartų per metus pareiga atliekama.
- **Subjektų skaičius** — kiek asmenų / įmonių paveikiami.

Pateikite skaičiavimą lentelėje. Jei tiksli statistika neprieinama — naudokite intervalą (min–max) ir aiškiai pažymėkite prielaidas.

## Data quality flags

Skill explicitly flags:

- Kai duomenų nėra ir vertinama kokybiškai — pažymėti "Kokybinis vertinimas, kiekybinių duomenų trūksta".
- Kai prielaidos labai jautrios — atlikti jautrumo analizę bent dviejų scenarijų principu (optimistinis / pesimistinis).
- Kai vertinimas remiasi kitų valstybių patirtimi — pažymėti, kokie konteksto skirtumai gali paveikti rezultatus Lietuvoje.

## Output format

Deliver:

1. **TRPV pažyma** — pilna pagal §"TRPV structure".
2. **Pagrindinių radinių santrauka** (1 puslapis) — politikos sprendimų priėmėjui.
3. **Rekomendacijos projekto rengėjui** — konkretūs siūlymai, kaip patikslinti normas, kad sumažėtų neigiamas poveikis arba korupcijos rizika.
4. **Atvirieji klausimai ir duomenų spragos** — ką dar reikėtų išsiaiškinti pilnai validuojant vertinimą.

## Quality checks

- Ar kiekvienai poveikio sričiai yra arba kiekybinis įvertinimas, arba aiškiai įvardyta, kodėl jis neįmanomas?
- Ar pasirinkimas tarp alternatyvų grindžiamas vertinimo rezultatais, o ne politiniu noru?
- Ar nurodyti stebėsenos rodikliai matuojami ir prieinami?
- Ar ES teisės atitiktis patikrinta su konkrečiomis direktyvomis ir reglamentais?
- Ar korupcijos rizikos vertinimas neapsiriboja klišinėmis frazėmis?

## Anti-patterns

Avoid:

- Vertinimo, kuriame visos alternatyvos staiga turi tik teigiamas pasekmes pasirinktosios atžvilgiu — tai signalas, kad analizė tarnauja sprendimui, o ne atvirkščiai.
- "Poveikis neigiamas, bet nereikšmingas" be skaitinio pagrindimo.
- "Korupcijos rizika maža, nes nustatytos kontrolės priemonės" — be konkrečių kontrolės mechanizmų aprašymo.
- Administracinės naštos vertinimo, kuris ignoruoja MVĮ specifiką (paprastai našta tenkanti vienai įmonei MVĮ atveju yra didesnė santykinai).

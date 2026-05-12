---
name: legal-act-amendment
description: Draft a Lithuanian amendment act (pakeitimo įstatymas, papildymo įstatymas, pripažinimo netekusiu galios įstatymas, nauja redakcija) or amendment of a poįstatyminis aktas. Trigger whenever the user says "parenk pakeitimo įstatymą", "surašyk papildymą", "išdėstyk straipsnį nauja redakcija", "pripažinti netekusiu galios", "pakeisk šį straipsnį", or asks to modify, supplement, repeal, or restate any norm of an įstatymas, kodeksas, Vyriausybės nutarimas, ar ministro įsakymas. Also use when the user already has a `legal-act-analysis` finding and wants the operative text. Produces ready-to-file amendment text following Lietuvos Respublikos teisėkūros pagrindų įstatymas and Teisės aktų projektų rengimo rekomendacijos formatting, with įsigaliojimas, pereinamosios nuostatos, and aiškinamasis raštas outline.
---

# Legal Act Amendment Drafting (Teisės akto pakeitimas)

Use this skill to produce the operative text of an amendment. It assumes the diagnostic work (what to change and why) is already done — if not, run `legal-act-analysis` first and bring its findings here.

## Scope

This skill covers four amendment forms recognised in Lithuanian legislative practice:

1. **Pakeitimas** — existing text is reworded.
2. **Papildymas** — new article / dalis / punktas is inserted.
3. **Pripažinimas netekusiu galios** — norm is repealed.
4. **Nauja redakcija** — straipsnis (or the whole act) is restated in full. Required when amendments cover roughly more than half of the article's volume, when numeration is reshuffled, or when changes are systemic.

It also covers the procedural attachments any draft needs: įsigaliojimas, pereinamosios nuostatos, lydintieji aktai, aiškinamasis raštas skeleton.

## Required inputs

Refuse to start drafting until you have:

- **Keičiamas aktas** — pilnas pavadinimas, originalus priėmimo Nr. ir data, galiojanti redakcija (su data ir Nr.). Always include all three; the act title alone is insufficient because consolidated redakcijos diverge.
- **Pakeitimų sąrašas** — kiekvienas pakeitimas su straipsnio/dalies/punkto nuoroda ir tipu (pakeitimas / papildymas / netekusiu galios / nauja redakcija).
- **Įsigaliojimo data** — konkreti data arba sąlyga (pvz., "kartu su X įstatymu", "praėjus 6 mėn. nuo paskelbimo").
- **Pereinamųjų nuostatų poreikis** — ar reikia reglamentuoti pradėtas procedūras, galiojančias sutartis, suteiktus leidimus.

If anything is missing, ask before drafting — drafting a pakeitimas against the wrong redakcija is the most common and costly mistake in this work.

## Drafting rules

### Title of the amending act

Format strictly:

```
LIETUVOS RESPUBLIKOS
[KEIČIAMO AKTO PAVADINIMAS] [STRAIPSNIO NR.] STRAIPSNIO PAKEITIMO
ĮSTATYMAS
```

Variants:

- One article changed → "X straipsnio pakeitimo".
- Multiple articles changed → "X, Y ir Z straipsnių pakeitimo".
- Mix of pakeitimas and papildymas → "X straipsnio pakeitimo ir [akto] papildymo Y straipsniu".
- Repealing only → "X straipsnio pripažinimo netekusiu galios".
- Restating the whole act → "[Akto pavadinimas] pakeitimo įstatymas" (the new redakcija is attached as priedas? — no, it is set out in the body, Article 1: "[Akto pavadinimas] išdėstomas nauja redakcija:").

### Article structure inside the amending act

Each substantive change is one straipsnis of the amending act. Use this template:

**For pakeitimas (rewording a dalis or punktas):**

```
1 straipsnis. [Keičiamo akto] [X] straipsnio pakeitimas
Pakeisti [keičiamo akto] [X] straipsnio [Y] dalį ir ją išdėstyti taip:
"[Y]. [Naujas tekstas.]"
```

**For papildymas (new dalis / punktas):**

```
2 straipsnis. [Keičiamo akto] [X] straipsnio papildymas [Y] dalimi
Papildyti [keičiamo akto] [X] straipsnį [Y] dalimi:
"[Y]. [Naujas tekstas.]"
```

**For pripažinimas netekusiu galios:**

```
3 straipsnis. [Keičiamo akto] [X] straipsnio pripažinimas netekusiu galios
Pripažinti netekusiu galios [keičiamo akto] [X] straipsnį.
```

**For nauja redakcija of an article:**

```
4 straipsnis. [Keičiamo akto] [X] straipsnio pakeitimas
Pakeisti [keičiamo akto] [X] straipsnį ir jį išdėstyti taip:
"[X] straipsnis. [Pavadinimas]
1. [Tekstas.]
2. [Tekstas.]
…"
```

### Įsigaliojimas and pereinamosios nuostatos

Always include a closing straipsnis covering įsigaliojimą and (where needed) pereinamąsias nuostatas:

```
[N] straipsnis. Įstatymo įsigaliojimas, taikymas ir įgyvendinimas
1. Šis įstatymas, išskyrus [išimtys], įsigalioja [data arba sąlyga].
2. [Pereinamoji nuostata — kas taikoma pradėtoms procedūroms, galiojančioms sutartims, suteiktiems leidimams.]
3. [Aukštesnės valdžios subjekto pavedimas priimti įgyvendinamuosius teisės aktus iki įsigaliojimo dienos, jei reikia.]
```

Įsigaliojimo data must respect Teisėkūros pagrindų įstatymo reikalavimą — pagal taisyklę įstatymas įsigalioja ne anksčiau nei kitą dieną po paskelbimo TAR ir paprastai numatomas vacatio legis (dažnai 3–6 mėn., išskyrus skubius atvejus).

### Cross-reference and renumbering

When inserting a new straipsnis between existing ones, do **not** renumber subsequent straipsnius — use the suffix notation: `15¹ straipsnis`, `15² straipsnis` (rašoma kaip "15(1) straipsnis" tekste, jei nėra galimybės naudoti viršutinio indekso). Renumeracija leidžiama tik kai aktas išdėstomas nauja redakcija.

When inserting a new dalis ar punktas viduryje — to paties leidžiamas tik išimtinai; paprastai naudokite indeksaciją (pvz., 3¹ dalis) arba įrašykite naujas dalis pabaigoje ir suprojektuokite kryžmines nuorodas.

### Linguistic and technical conventions

- Vartokite imperatyvinę formą: "Pakeisti…", "Papildyti…", "Pripažinti netekusiu galios…".
- Cituojamą naują tekstą visada apjuoskite kabutėmis ("…") ir užbaigite tašku kabučių viduje.
- Nevartokite santrumpų, jei jos nėra nustatytos pačiame keičiamame akte.
- Pavadinimuose institucijos rašomos pilnai, vėliau galima vartoti įvestą santrumpą.
- Datas rašykite formatu: "2026 m. sausio 1 d."

### Lydintieji aktai

If amending an įstatymas triggers need to amend related įstatymus or poįstatyminius aktus, list them in the aiškinamasis raštas and prepare a paketas. Do not embed amendments of other acts in the same projektas unless they are inseparable.

## Aiškinamojo rašto skeleton

Every amendment projektas requires an aiškinamasis raštas. Generate it alongside the amendment with these sections:

1. Įstatymo projekto rengimą paskatinusios priežastys, parengto projekto tikslai ir uždaviniai.
2. Įstatymo projekto iniciatoriai ir rengėjai.
3. Kaip šiuo metu yra reguliuojami projekte aptarti teisiniai santykiai.
4. Kokios siūlomos naujos teisinio reguliavimo nuostatos ir kokių teigiamų rezultatų laukiama.
5. Galimos neigiamos pasekmės priėmus įstatymą ir kokių priemonių reikėtų imtis joms išvengti.
6. Kokią įtaką priimtas įstatymas turės kriminogeninei situacijai, korupcijai.
7. Kaip įstatymo įgyvendinimas atsilieps verslo sąlygoms ir jo plėtrai.
8. Įstatymo inkorporavimas į teisinę sistemą, kokius teisės aktus būtina priimti, pakeisti ar pripažinti netekusiais galios.
9. Ar projektas parengtas laikantis valstybinės kalbos, teisės normų reikalavimų ir Europos žmogaus teisių konvencijos.
10. Ar projektas atitinka Europos Sąjungos teisę.
11. Reikalingi įgyvendinamieji teisės aktai (rengėjai, terminai).
12. Numatomas teisinio reguliavimo poveikio vertinimas (atskirai prie sudėtingesnių aktų — žr. `legal-act-impact-assessment`).
13. Lėšų poreikis ir finansavimo šaltiniai.
14. Konsultacijos su visuomene rezultatai.
15. Projekto rengėjas (vardas, pavardė, pareigos, institucija).

Punktus, kurie netaikomi, palikite su žyma "Netaikoma" ir trumpu paaiškinimu — netraukite jų išvis.

## Output format

Always deliver in this order:

1. **Pakeitimo įstatymo (ar kito akto) projekto tekstas** — pilnas, gatavas registruoti.
2. **Pastabos rengėjui** — trumpas sąrašas: redakcijos data, kurią naudojau; numatytas vacatio legis; lydintieji aktai, kuriuos rekomenduoju keisti kartu; rizikos, į kurias verta atkreipti dėmesį (pvz., konstitucingumo, ES teisės, retroaktyvumo).
3. **Aiškinamojo rašto skeletas** — su užpildytais 1, 3, 4, 8, 10, 11 punktais ir žymomis kituose.

## Quality checks before delivering

- Patikrinkite, ar visas tekstas, esantis kabutėse, atitinka teisėkūros stilių (be motyvinių frazių, be kanceliarinių klišių).
- Nei vienoje vietoje nesakykite "ir kt." ar "ir pan." — teisės akte tai uždrausta.
- Visi kryžminiai vienos akto vidaus nuorodos — patikrinti, ar nenumeruoja straipsnių, kurie neegzistuoja po pakeitimo.
- Įsigaliojimo data — patikrinkite, ar užtikrintas vacatio legis, ypač jei nustatomos naujos pareigos asmenims.
- Pereinamosios nuostatos — ar nesukuriama retroaktyvaus taikymo, prieštaraujančio Konstitucijai.
- Jei keičiamas kodeksas — patikrinkite, ar atitinkamai keičiamos susijusios straipsnių nuorodos kitose kodekso vietose.

## Anti-patterns

Avoid:

- Drafting against an outdated redakcija — always anchor to TAR galiojančios redakcijos data.
- "Pataisyti" / "patikslinti" — vartokite tik standartinius veiksmažodžius: pakeisti, papildyti, pripažinti netekusiu galios, išdėstyti nauja redakcija.
- Kelių skirtingų aktų pakeitimų pynimo viename projekte be lydinčiojo paketo logikos.
- Politinių motyvų rašymo operatyvinėje teksto dalyje — jiems vieta tik aiškinamajame rašte.
- "Šis straipsnis taikomas atgaline data" — retroactivumas leistinas tik labai siaurai (paprastai švelnesnė atsakomybė); kitais atvejais perspėkite vartotoją.

## Examples

**Example 1 — pakeitimas of a single dalis:**

Input: "Pakeisti CK 6.193 str. 2 d., kad sutarties aiškinimas atsižvelgtų į sąžiningumo principą."

Output (operatyvinė dalis):

```
1 straipsnis. Lietuvos Respublikos civilinio kodekso 6.193 straipsnio pakeitimas
Pakeisti Lietuvos Respublikos civilinio kodekso 6.193 straipsnio 2 dalį ir ją išdėstyti taip:
„2. Jeigu sutarties sąlygos yra dviprasmiškos, jos aiškinamos vadovaujantis sąžiningumo principu ir sutarties tikslu, atsižvelgiant į sutarties sudarymo aplinkybes, šalių elgesį po sutarties sudarymo, papročius ir kitas reikšmingas aplinkybes."
```

**Example 2 — papildymas with a new dalis:**

Input: "Papildyti VAĮ 8 str. nauja dalimi dėl elektroninio dokumentų pateikimo."

Output:

```
1 straipsnis. Lietuvos Respublikos viešojo administravimo įstatymo 8 straipsnio papildymas 4 dalimi
Papildyti Lietuvos Respublikos viešojo administravimo įstatymo 8 straipsnį 4 dalimi:
„4. Asmuo turi teisę visus šiame straipsnyje nurodytus dokumentus pateikti elektroninėmis priemonėmis per Elektroninius valdžios vartus. Viešojo administravimo subjektas negali atsisakyti priimti elektroninėmis priemonėmis pateikto dokumento, jeigu jis atitinka šio įstatymo ir kitų teisės aktų nustatytus reikalavimus."
```

---
name: legal-act-consolidation
description: Produce a consolidated (konsoliduota) version of a Lithuanian teisės aktas after one or more amendments, or generate a "lyginamasis variantas" / redline showing what changes between two redakcijos. Trigger when the user says "parenk lyginamąjį variantą", "konsoliduota redakcija", "redline", "pažymėk, kas pasikeitė", "kokia bus nauja redakcija po pakeitimų", or provides a base act plus one or more pakeitimo įstatymų and asks to integrate them. Useful before submitting a paketas to TAIS, before client consultation, or when explaining to non-lawyers what an amendment actually changes.
---

# Legal Act Consolidation and Redline (Konsolidavimas ir lyginamasis variantas)

This skill integrates amendments into a base act (konsolidavimas) and/or produces a marked-up version showing exactly what changes (lyginamasis variantas).

## When to use

Trigger when:

- The user has a base act and one or more pakeitimo įstatymų and wants the resulting consolidated text.
- The user has prepared a pakeitimo įstatymo projektą and wants to see what the affected straipsniai will look like after adoption (mandatory exhibit for Seimo komitetų svarstymo).
- The user wants a side-by-side redline for client explanation, derinimo procedūros, or visuomenės konsultacijų.
- The user asks "kuri redakcija bus galiojanti po įsigaliojimo".

## Inputs

Refuse to start until you have:

1. **Bazinis aktas** — pilnas tekstas arba aiški nuoroda į konkrečią galiojančią redakciją (TAR Nr., redakcijos data).
2. **Visi pakeitimo aktai** — kiekvienas su priėmimo data, Nr., įsigaliojimo data.
3. **Pageidaujama tikslo data** — kokios redakcijos vartotojas nori (po visų pakeitimų / po konkretaus pakeitimo / hipotetinė po dar nepriimto projekto).
4. **Pageidaujamas formatas** — tik konsoliduota redakcija, tik lyginamasis variantas, ar abu.

If the user provides only a part of an act and partial amendments, explicitly note that the consolidation will be local (only for the affected straipsniai), not akto apimties.

## Konsolidavimo metodas

Process each pakeitimo aktą in chronological order of įsigaliojimo:

1. **Pakeitimas** — find the affected dalis/punktas in the base act, replace its text with the new wording from the pakeitimo aktas.
2. **Papildymas** — insert the new straipsnis/dalis/punktas at the indicated position, using indekso notaciją (15¹, 15²) when inserted mid-sequence.
3. **Pripažinimas netekusiu galios** — mark the affected unit as "[Straipsnio / dalies / punkto numeris] neteko galios nuo [data, Pakeitimo įstatymo Nr.]". Do not delete — Lithuanian practice keeps the number with a footnote so cross-references remain stable.
4. **Nauja redakcija** — replace the entire affected unit with the new wording.

After applying all pakeitimus, the consolidated text must:

- Reflect the state of the act at the requested data.
- Contain footnotes (or end-of-article notes) referencing the pakeitimo aktą (Nr., data, įsigaliojimo data) for every changed unit.
- Preserve straipsnių numeraciją (even with indeksai), unless the act was reissued nauja redakcija — then use the new numeration.

Use this footnote template for changed units:

```
[Straipsnio / dalies / punkto numeris] dalies redakcija nuo [data]:
[Pakeista įstatymu / Įrašyta įstatymu / Pripažinta netekusia galios įstatymu]
Nr. [XX-XXXX], [priėmimo data], paskelbtu TAR [paskelbimo data].
```

## Lyginamojo varianto (redline) metodas

Produce a side-by-side or in-line comparison. For Cowork output, prefer in-line marking using:

- **Strikethrough** for išbraukiamą tekstą — represent in plain text as `~~išbraukiamas tekstas~~` if using Markdown, or `<del>…</del>` if rendering as HTML.
- **Underline / bold** for naują tekstą — `**naujas tekstas**` in Markdown or `<ins>…</ins>` in HTML.
- **No change** — plain text.

For straipsnių grouping, use this layout per amended unit:

```
[Straipsnio Nr.] straipsnis. [Pavadinimas]

Galiojanti redakcija                       | Siūloma redakcija
-------------------------------------------|-------------------------------------------
[esamas tekstas su strikethrough          | [naujas tekstas su pažymėtais
ten, kur naikinama]                        | naujais žodžiais]
```

For longer documents, switch to in-line marking inside the consolidated text — this is what Seimo svarstymo procedūra actually expects.

Always include a header block before the redline:

```
LYGINAMASIS VARIANTAS

Bazinis aktas: [pavadinimas, Nr., redakcijos data]
Lyginamoji riba: [data arba "po pakeitimo įstatymo Nr. XX-XXXX įsigaliojimo"]
Apimtis: [straipsniai, kurie keičiami]
Pažymėjimo legenda:
- ~~Išbrauktas tekstas~~ — naikinamos formuluotės.
- **Pažymėtas tekstas** — įrašomos formuluotės.
- Nepažymėtas tekstas — galiojanti redakcija nesikeičia.
```

## Output format

Deliver, in order:

1. **Antraštė ir metaduomenys** — bazinis aktas, įvertintos redakcijos data, kokie pakeitimai įtraukti.
2. **Konsoliduota redakcija** (jei prašoma) — pilnas tekstas po pakeitimų su išnašomis.
3. **Lyginamasis variantas** (jei prašomas) — pažymėtas pakeitimų matomumas.
4. **Pakeitimų suvestinė** — trumpa lentelė: kiekvienam pakeitimui — pakeitimo aktas, straipsnis, pakeitimo tipas (pakeitimas / papildymas / netekęs galios / nauja redakcija), trumpas turinys.
5. **Pastabos** — radyti kryžminių nuorodų konfliktai, neaiškumai, perspėjimai (pvz., "X straipsnyje liko nuoroda į Y dalį, kuri pripažinta netekusia galios — rekomenduotina atitinkamai pakeisti").

## Quality checks

- Visi pakeitimai taikyti chronologine įsigaliojimo tvarka.
- Numeracija išlaikyta (jokie straipsniai ar dalys "praleisti" be paaiškinimo).
- Kiekvienam pakeitimui yra išnaša su pakeitimo akto identifikacija.
- Lyginamajame variante kiekvienas pažymėjimas atitinka realų pakeitimo akto tekstą — nepridedama ir neatimama nieko, ko nėra pakeitimo akte.
- Pripažintos netekusiomis galios nuostatos pažymėtos, bet jų vieta (numeris) išsaugota.
- Kryžminės nuorodos vidiniame akto tekste patikrintos — ar po pakeitimo jos vis dar nukreipia į egzistuojančias normas.

## Anti-patterns

Avoid:

- "Sutvarkymo" pakeitimų, kurių pakeitimo aktas nedaro (pvz., terminų suvienodinimas, jei jis nėra dalis pakeitimo akto teksto). Konsoliduota redakcija turi atspindėti tik tai, kas formaliai priimta.
- Naikinimo be žymos — visada palikite pripažintos netekusia galios nuostatos vietą, kad išliktų kryžminių nuorodų stabilumas.
- Numeracijos perdarymo, jei pakeitimo aktas to nedaro — naują numeraciją įveda tik nauja redakcija.
- Lyginamojo varianto, kuriame pažymėtas tekstas neatitinka pakeitimo akto formuluotės (pvz., perfrazuotas, "patobulintas"). Lyginamasis variantas yra faktinis, ne stilistinis dokumentas.

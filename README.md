# Legal_stuff

Projektas darbui su LR teisės aktais. Apima šešis Claude skills — paieška, analizė, pakeitimų rengimas, naujų aktų rengimas, poveikio vertinimas, konsolidavimas.

## Struktūra

```
Legal_stuff/
├── CLAUDE.md                    # Projekto kontekstas (Claude jį nuskaito automatiškai)
├── README.md                    # Šis failas
├── .claude/
│   └── skills/                  # Šeši specializuoti skills
│       ├── legal-act-research/
│       ├── legal-act-analysis/
│       ├── legal-act-amendment/
│       ├── legal-act-drafting/
│       ├── legal-act-impact-assessment/
│       └── legal-act-consolidation/
├── projects/                    # Konkretūs darbai (vienas poaplankis = vienas projektas)
├── templates/                   # Pakartotinai naudojamos struktūros
└── research/                    # Analitinės pažymos, jurisprudencijos suvestinės
```

## Skills

| Skill | Trigeris | Rezultatas |
|-------|----------|------------|
| **legal-act-research** | "kas reglamentuoja…", "kas keičiasi nuo…", "kokia galiojanti redakcija" | Struktūrizuota tyrimo pažyma su normomis, pakeitimų chronologija, jurisprudencija |
| **legal-act-analysis** | "ką reikia keisti", "kokios spragos", "ar atitinka ES teisę" | Diagnostinė ataskaita: radiniai, klasifikacija, rizika, rekomenduojamas veiksmas |
| **legal-act-amendment** | "parenk pakeitimo įstatymą", "išdėstyk nauja redakcija" | Pakeitimo įstatymo tekstas + aiškinamojo rašto skeletas |
| **legal-act-drafting** | "parenk įstatymo projektą", "reikia naujo nutarimo" | Naujas teisės aktas pagal Teisėkūros pagrindų įstatymo struktūrą |
| **legal-act-impact-assessment** | "TRPV", "poveikio vertinimas", "antikorupcinis vertinimas" | Pilna TRPV pažyma arba atskira antikorupcinio / administracinės naštos vertinimo dalis |
| **legal-act-consolidation** | "lyginamasis variantas", "konsoliduota redakcija", "redline" | Konsoliduotas tekstas su išnašomis ir/arba lyginamasis variantas |

## Tipinis ciklas

`research → analysis → impact-assessment → amendment/drafting → consolidation`

Pavyzdys: klientui reikia keisti VPĮ dėl naujos ES direktyvos perkėlimo.

1. **research** suranda dabartinę VPĮ redakciją, susijusius poįstatyminius aktus, jau priimtus ir laukiančius pakeitimus, ESTT praktiką.
2. **analysis** įvardija, kurie VPĮ straipsniai prieštarauja direktyvos formuluotėms, kurie yra spragos, ką siūloma keisti.
3. **impact-assessment** įvertina poveikį tiekėjams, perkančiosioms organizacijoms, biudžetui, administracinei naštai.
4. **amendment** parengia pakeitimo įstatymo tekstą su aiškinamuoju raštu.
5. **consolidation** parengia lyginamąjį variantą Seimo komitetui ir konsoliduotą redakciją suinteresuotiems subjektams.

## Skills naudojimas

Skills suaktyvėja automatiškai pagal kalbos signalus — nereikia jų vadinti vardais. Pavyzdžiui:

- "Kas reglamentuoja viršvalandžių apmokėjimą?" → `legal-act-research`
- "Parenk DK 144 str. pakeitimo įstatymą, kad koeficientas būtų 2,0" → `legal-act-amendment`
- "Kokia bus DK 144 str. redakcija po šio pakeitimo?" → `legal-act-consolidation`

Galima ir aiškiai paprašyti: "Naudok legal-act-impact-assessment ir įvertink poveikį verslui."

## Naudingos nuorodos

- TAR — https://e-tar.lt
- e-Seimas — https://e-seimas.lrs.lt
- Konstitucinis Teismas — https://lrkt.lt
- LAT / LVAT bylos — https://eteismai.lt
- ESTT — https://curia.europa.eu
- EUR-Lex — https://eur-lex.europa.eu

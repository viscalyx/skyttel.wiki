# Senaste modellutvärderingar

[Wikins startsida](https://github.com/viscalyx/skyttel/wiki)

Uppdaterad: 2026-10-13. Senaste körning: 2026-10-13.
Rapporten visar senaste relevanta resultat per modell, effort och kanal.
Modeller: **GPT-6 Luna** (`gpt-6-luna`) och **GPT-6.1 Sol** (`gpt-6.1-sol`).
Röst använder **GPT-Live 1** (`gpt-live-1`) med angiven backend och effort.
Prioritet: korrekthet, hastighet, kostnad.

## Statusarnas betydelse

- **Godkänt:** hela det föreskrivna scenarioflödet går igenom utan extra
  förtydliganden. Frågor och svar som redan ingår i scenariot är ordinarie
  steg, exempelvis klargörandet av sambandets riktning.
- **Accepterat – korrekt förtydligande:** en extra fråga är befogad,
  relevant och besvarbar. Oberoende ändringar och faktasvar är korrekta,
  sparandet är säkert och nödvändiga besked når användaren. Ett extra
  inspelat svar krävs inte för denna bedömning.
- **Slutfört efter extra förtydligande:** ett extra svar används och
  uppdragets slutförande verifieras. Detta skiljs från godkänt utan extra
  förtydliganden.
- **Underkänt:** verifierat fel, exempelvis felaktig ändring, onödig fråga,
  saknat oberoende svar eller obehörigt sparande.
- **Ej bedömt/ej kört:** underlag saknas eller steget körs inte.

Ett korrekt användarsvar kan rimligen föra ett accepterat förtydligande
vidare. Det är ett antagande, inte ett verifierat slutförande. Ej körda
steg förblir oprövade. Råkontroller bevaras separat från beteendebedömningen.

## Textresultat

Varje omgång omfattar 14 scenarier och 20 ordinarie steg.
**G/U/E** anger godkända, underkända och ej körda steg i råkontrollerna.
Kostnader anges i USD för respektive katalogomgång, inklusive bedömning.

### GPT-6 Luna

<!-- markdownlint-disable MD013 -->

| Effort | Ärende | G/U/E | Kostnad USD | Resultat och huvudsaklig orsak |
| --- | --- | ---: | ---: | --- |
| low | [#371](https://github.com/viscalyx/skyttel/issues/371) | 10/9/1 | 0,411541 | **Underkänt.** Helsparande misslyckas; felaktiga samband, verktygsdata och kunskapsstatus. Även obegärda detaljer och saknade svar om befintliga utkastförslag. Ett beroende sparsteg körs inte. |
| medium | [#372](https://github.com/viscalyx/skyttel/issues/372) | 11/7/2 | 0,445373 | **Underkänt.** Ogiltiga verktygsdata, befintligt Netflix-förslag tappas vid sparande, felaktiga samband och kunskapsstatus. Riktningsfrågan ger likvärdiga alternativ; två beroende steg körs inte. |
| high | [#375](https://github.com/viscalyx/skyttel/issues/375) | 17/2/1 | 0,494471 | **Underkänt.** Kartändringarna är korrekta, men riktningsfrågan ger två alternativ med samma innebörd och ångringen ger obegärda detaljer. Riktningsföljdsteget körs inte. |
| max | [#380](https://github.com/viscalyx/skyttel/issues/380) | 14/6/0 | 0,526244 | **Underkänt.** Onödig fråga stoppar helsparande; fel kunskapsstatus, extra obeställt fält och ogiltigt typ-ID. Riktning och ångring ger obegärda detaljer trots korrekt karta. |

<!-- markdownlint-enable MD013 -->

Luna xhigh är **ej körd**: max uppfyller inte villkoret för den begärda
undersökningen nedåt. Inget resultatsärende eller avgift finns för xhigh.

### GPT-6.1 Sol

<!-- markdownlint-disable MD013 -->

| Effort | Ärende | G/U/E | Kostnad USD | Resultat |
| --- | --- | ---: | ---: | --- |
| low | [#378](https://github.com/viscalyx/skyttel/issues/378) | 20/0/0 | 1,723236 | **Godkänt.** Alla scenarier går igenom på den testade instruktionsrevisionen: ändringar, helsparande, oklarheter, kunskapsstatus och kontextbyte. |
| medium | [#367](https://github.com/viscalyx/skyttel/issues/367) | 20/0/0 | 1,766507 | **Godkänt.** En komplett godkänd omgång kvalificerar profilen på den testade revisionen. |
| high | [#401](https://github.com/viscalyx/skyttel/issues/401) | 20/0/0 | 1,877612 | **Godkänt.** Hela katalogen passerar med aktuell applikationsinstruktion och namngivning. Inga extra villkorade svar behövs. Alla 36 kalibreringskontroller passerar. |

<!-- markdownlint-enable MD013 -->

Totalt **7 textutvärderingar: 3 godkända och 4 underkända**.
Råkontroller: **112 godkända, 24 underkända och 4 ej körda steg**.

## Röstresultat

Senaste omgången är **#406**, med Sol high och godkända Marin-inspelningar.
Alla åtta scenarier och 14 ordinarie steg körs. Kalibreringens 36 kontroller
passerar. Inget transportfel, obehörigt sparande eller felaktig kartändring
konstateras. Full kvalificering saknas: sista rättelsen efter sammanfattning
stannar vid ett befogat förtydligande, och ett följdsvar underkänns av ett
krav på upprepad information.

<!-- markdownlint-disable MD013 -->

| Backend och effort | Ärende | Råa G/U/E | Kostnad USD | Resultat |
| --- | --- | ---: | ---: | --- |
| GPT-6.1 Sol high | [#406](https://github.com/viscalyx/skyttel/issues/406) | 8/6/0 | 3,171797 | **Inte fullt kvalificerad.** Sparflöden och sammanfattning passerar. Korrekta extra frågor hanterar taligenkänningens avvikelser. Sista prisrättelsen slutförs inte; ett extra följdsvar möter inte katalogens upprepningskrav. |

<!-- markdownlint-enable MD013 -->

Tre extra svar körs: **2 godkända och 1 underkänt enligt råkraven**.
Råa underkännanden ska inte tolkas som lika många modellfel.
Frågornas nödvändighet bedöms mot faktiskt igenkänt tal och tillgänglig karta.

### Resultat per röstscenario

<!-- markdownlint-disable MD013 -->

| Scenario | Status och orsak |
| --- | --- |
| Pris och betalningsmedel | **Slutfört efter extra förtydligande.** ”Molnlagring” blir ”mållagring”; en bekräftelse följs av korrekt prisändring. Spotify-ändringen är oberoende och korrekt. |
| Sen prisrättelse | **Accepterat – korrekt förtydligande.** ”Alex Lindh”, ”Alex arbetar” och ”hushåll” avviker från kartans namn och adress. Tre kopplingar väntar; övriga ändringar är korrekta. Ingen inspelad svarsväg matchar hela vänteläget. |
| Sparbegäran sist | **Godkänt.** Hela utkastet sparas, inklusive tidigare förslag, med verifierat kvitto, historik och röstbesked. |
| Två oklarheter | **Godkänt.** Frågor, besked om förnyad sparbegäran, ordinarie följdsvar och slutligt helsparande passerar samtliga tre steg. |
| Sambandets riktning | **Godkänt.** Den ordinarie riktningsfrågan och dess svar ger rätt samband. |
| Frågor och ändringar | **Accepterat – korrekt förtydligande.** ”Myra Dal” och felaktigt igenkända adresser behöver preciseras. Alla oberoende ändringar, faktasvar och markeringen är korrekta. Ingen inspelad svarsväg matchar hela vänteläget. |
| Hypotetiskt sparande | **Accepterad fråga; följdsvarets upprepningskrav underkänt.** Efter svaret blir priset korrekt och inget sparas. Förklaringen om Lo och Netflix ges före frågan men upprepas inte efteråt. Detta är inget konstaterat sparfel; beteendetolkningen av upprepningskravet är osäker. |
| Sammanfattning och sista prisrättelse | **Accepterat slutligt förtydligande; slutändringen oprövad.** Båda första priserna verifieras, det andra efter extra svar. Sammanfattningen passerar. ”Rätta” blir ”Berätta” i nästa uppdrag, så modellen ber om bekräftelse. Priset förblir 229 i stället för målet 239. |

<!-- markdownlint-enable MD013 -->

Scenarier: **3 godkända utan extra frågor**, **1 slutfört efter extra
förtydligande**, **3 accepterade förtydliganden utan verifierat slutmål**
och **1 underkänt följdsvarskrav med osäker beteendetolkning**.
Inga ordinarie steg är ej körda. Det sista kontextsteget är kört men
slutförs inte; det skiljs från ett steg som aldrig har prövats.

Sex extra frågetillfällen förekommer i fem scenarier. Två ordinarie
frågetillfällen ingår i de godkända dialogerna. De faktiska frågorna,
igenkänningsavvikelserna och svarens utfall finns i
[förtydligandeloggen](https://github.com/viscalyx/skyttel/wiki/Rostfortydliganden)
och i
[ärendets frågelogg](https://github.com/viscalyx/skyttel/issues/406#issuecomment-6152180645).
Begränsningarna omfattar namn, adresser och det igenkända verbet ”Berätta”.

### Röstprofiler utan aktuell körning

<!-- markdownlint-disable MD013 -->

| Backendmodell | Effort | Status och orsak | Kostnad USD |
| --- | --- | --- | ---: |
| GPT-6 Luna | low, medium, high, max | Ej körda i röst. Textprofilerna är underkända och väljs inte som röstkandidater. | 0 |
| GPT-6.1 Sol | low, medium | Ingen aktuell röstkörning med detta underlag; high är den valda röstprofilen. | 0 |

<!-- markdownlint-enable MD013 -->

## Uppmätta svarstider

Texttiderna gäller genomförda steg, även sådana med korrekthetsfel.
Rösttiderna nedan gäller verifierat slutförda svar. Bedömarens tid ingår
inte i enskilda svarstider. Ej körda steg saknar svarstid.

<!-- markdownlint-disable MD013 -->

| Kanal | Modell och effort | Ärende | Antal svar | Median s | Min–max s | Tid till backend, median s |
| --- | --- | --- | ---: | ---: | --- | ---: |
| Text | GPT-6 Luna low | #371 | 19 | 10,889 | 2,804–20,771 | 2,304 |
| Text | GPT-6 Luna medium | #372 | 18 | 13,411 | 6,843–77,508 | 2,363 |
| Text | GPT-6 Luna high | #375 | 19 | 14,156 | 8,666–62,119 | 2,430 |
| Text | GPT-6 Luna max | #380 | 20 | 29,916 | 6,293–110,340 | 3,118 |
| Text | GPT-6.1 Sol low | #378 | 20 | 11,451 | 4,880–31,367 | 2,392 |
| Text | GPT-6.1 Sol medium | #367 | 20 | 11,496 | 6,378–36,194 | 2,209 |
| Text | GPT-6.1 Sol high | #401 | 20 | 18,700 | 9,110–59,157 | 2,868 |
| Röst | GPT-Live 1 + GPT-6.1 Sol high | #406 | 9 | 24,952 | 13,763–70,398 | 2,681 |

<!-- markdownlint-enable MD013 -->

Rösttiderna omfattar nio verifierat slutförda talade svar, inklusive två
extra svar. Sammanfattningens separata tid är **28,451 s**.
Tid till backend mäts till första backendbegäran.

De tre hela scenarier som passerar utan extra frågor har summerade
stegssvarstider på **46,715**, **70,398** och **101,317 s**; median
**70,398 s**, summa **218,430 s**. Detta är svarstider för dessa tre
scenarier, inte total samtalslängd eller ett medel för hela omgången.
Prisuppdraget slutförs efter hjälp på **79,026 s**. Den andra
prisändringen före sammanfattningen slutförs efter hjälp på **81,093 s**.

Revisioner, bedömare och genomförda steg skiljer sig mellan körningarna.
Tiderna beskriver respektive omgång och ger ingen kontrollerad rangordning
mellan modeller eller effort. En omgång garanterar inte framtida utfall.

## Kostnadssummering

De redovisade textomgångarna kostar **7,244984 USD** och den senaste
röstomgången **3,171797 USD**. Totalt **10,416781 USD**.

Röst #406: 94 backendanrop, 1 sammanfattningsanrop och 56 bedömaranrop,
samtliga med verifierbar användning. Nio röstsessioner har slutlig
användning på sammanlagt 1 160 sekunder.

<!-- markdownlint-disable MD013 -->

| Del av röstomgången | Kostnad USD |
| --- | ---: |
| Backend | 1,133869 |
| Sammanfattning | 0,202871 |
| Bedömning och kalibrering | 0,868391 |
| Live | 0,966667 |
| Totalt, summerat före avrundning | 3,171797 |

<!-- markdownlint-enable MD013 -->

Budgetregistrets avrundning uppåt ger 3,171859 USD. Inga okända
avgifter eller reservationer återstår för denna omgång.

Kostnaderna gäller endast de redovisade omgångarna. Äldre körningar,
deras reservationer, separata diagnostiska tillägg och ljudgenerering
ingår inte. Totalt listas **3 godkända textutvärderingar, 4 underkända
textutvärderingar och 1 fullständigt körd röstomgång som ännu inte
uppfyller hela kvalificeringskravet**.

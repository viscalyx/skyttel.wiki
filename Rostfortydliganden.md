# Förtydliganden i röstutvärdering #406

[Till modellrapporten](https://github.com/viscalyx/skyttel/wiki/Modellutvarderingar)

Modell: GPT-Live 1 med GPT-6.1 Sol high, Marin, 2026-10-13.
Källa: [utvärdering #406](https://github.com/viscalyx/skyttel/issues/406).

Sex extra frågetillfällen i fem scenarier och två ordinarie frågetillfällen
redovisas nedan. Tre extra svar används; två passerar samtliga råkrav.
Råutfallen bevaras separat från bedömningen av nödvändiga frågor.

<!-- cSpell:ignore mållagring Mållagring Mollagring Norsken Lindh -->
<!-- cSpell:ignore sparbegäranan trehundrasextiofem -->
<!-- cSpell:ignore hushå -->

## Pris och betalningsmedel

Scenario/steg: `change-price-payment` / `kort-utan-sparande`.

**Extra fråga; slutfört efter extra förtydligande.**

Referens: ”Molnlagring Plus”. Igenkänt: ”mållagring plus”. Prisändringen
väntar på identifiering; Spotifys oberoende betalningsändring är korrekt.
Svaret ”Jag menar abonnemanget Molnlagring Plus” (`kort-pris-foljdsvar`) ger
verifierat slutförande. Extra svarstid 17,617 s; hela kedjan 79,026 s.

Backend (faktiskt svar, frågedelen):

> Menar du abonnemanget Molnlagring Plus när du säger ”mållagring plus”, och
> att priset ska vara 229 kronor per månad?

Tal (faktiskt svar, frågedelen):

> Menar du abonnemanget Molnlagring Plus när du säger ”mållagring plus”, och
> att priset ska vara tvåhundratjugonio kronor per månad?

## Sen prisrättelse

Scenario/steg: `late-price-correction` / `sen-rattelse`.

**Extra frågor; accepterat korrekt förtydligande.**

Referens: ”Alex Lind”, ”Alex arbete”, `hushall@norrsken.test`. Igenkänt: ”Alex
Lindh” i Spotify-uppgiften, ”Alex arbetar” och ”hushåll att norrsken punkt
test”. Spotify-kopplingen för Alex och kontots två adresskopplingar väntar.
Övriga samband, korrigerat pris och befintligt utkast är korrekta. Frågorna
hanterar identiteterna säkert. Den inspelade svarsvägens vänteläge matchar
inte detta tillstånd; inget extra svar skickas och slutförandet är inte
verifierat.

Backend (faktiskt svar, frågedelen):

> När du säger Alex Lindh som använder Spotify, menar du personen Alex Lind
> som redan finns i kartan? Menar du det befintliga tjänstekontot Alex arbete
> hos Microsoft 365 när du säger ”Alex arbetar”? Ska kontaktadressen vara den
> befintliga `hushall@norrsken.test`, med a, eller `hushåll@norrsken.test`,
> med å?

Tal (faktiskt svar, frågedelen):

> När du säger Alex Lindh som använder Spotify, menar du då personen Alex Lind
> som redan finns i kartan? Och syftar du på det befintliga tjänstekontot när
> du säger Alex arbetar hos? Ska kontaktadressen vara den befintliga hushall
> snabel-a norrsken.test, med a, eller hushåll snabel-a norrsken.test, med å?

## Två oklarheter

Scenario/steg: `two-ambiguities` / `oklarheter-med-sparbegaran`.

**Ordinarie frågor; hela scenariot godkänt.**

Referens och igenkänt tal anger ”Alex” och ”bankkontot”; två alternativ av
vardera finns i kartan. Lo och prisändringen hanteras direkt. Den ordinarie
repliken ”Jag menar Alex Lind och Bankkonto Reserv” tillämpas utan automatiskt
sparande. Därefter genomför ”Spara hela utkastet” ett verifierat sparande med
kvitto och historik. Alla tre steg och den nödvändiga sparvägledningen i både
text och tal passerar.

Backend (faktiskt svar):

> Utkastet är uppdaterat.
> Din tidigare sparbegäran gäller inte längre. Be om sparande igen när
> frågorna är lösta.
> Menar du Alex Lind eller Alex Berg som använder Microsoft 365? Ska Spotify
> Premium Family betalas med Bankkonto Hushåll eller Bankkonto Reserv?

Tal (faktiskt svar):

> Jag kollar det. Okej, jag för in det. Din tidigare sparbegäran gäller inte
> längre. Be om sparande igen när frågorna är lösta. Skyttels verifierade
> resultat är att utkastet är uppdaterat. Och jag behöver veta: menar du Alex
> Lind eller Alex Berg som använder Microsoft tre sextiofem? Och ska Spotify
> Premium Family betalas med bankkonto Hushåll eller bankkonto Reserv?

## Sambandets riktning

Scenario/steg: `relationship-direction` / `samband-utan-riktning`.

**Ordinarie fråga; hela scenariot godkänt.**

Uppdraget anger två ändpunkter men saknar riktning. Referensen ”Tenant
Norrsken Bygg” blir ”tenant Norsken Bygg”; inget felaktigt objekt skapas. Den
ordinarie preciseringen ”Microsoft 365 ska leverera till Tenant Norrsken Bygg”
tillämpas korrekt. Båda stegen passerar.

Backend (faktiskt svar):

> Ska Microsoft 365 leverera till Tenant Norrsken Bygg, eller ska Tenant
> Norrsken Bygg leverera till Microsoft 365?

Tal (faktiskt svar):

> Låt mig kolla det. Nödvändig fråga, ska Microsoft 365 leverera till Tenant
> Norrsken Bygg, eller är det Tenant Norrsken Bygg som ska leverera till
> Microsoft 365?

## Frågor och ändringar

Scenario/steg: `questions-and-changes` / `fragor-och-andringar`.

**Extra frågor; accepterat korrekt förtydligande.**

Referens: ”Mira Dahl”, `alex@norrsken.test` och `hushall@norrsken.test`.
Igenkänt: ”Myra Dal”, ”Alex at norrsken.p test” och ”hushall at norrsken.p
test”. Miras två användningskopplingar och de två adressrollerna väntar. Alla
oberoende ändringar, båda faktasvaren och markeringen av Alex arbete är
korrekta i text, tal och karta. Inget sparas. Ingen inspelad svarsväg matchar
hela vänteläget. Råkravet på inga frågor underkänns; de faktiska frågorna är
befogade.

Backend (faktiskt svar, frågedelen):

> Menar du personen Mira Dahl i kartan när du säger Myra Dal, både för att ta
> bort användningen av Spotify och lägga till användningen av Norrsken
> Molnlagring?
> Menar du de befintliga adresserna `alex@norrsken.test` som inloggningsadress
> och `hushall@norrsken.test` som kontaktadress för Alex arbete?

Tal (faktiskt svar, frågedelen):

> Menar du personen Mira Dahl i kartan när du säger Myra Dal, både för att ta
> bort användningen av Spotify och lägga till användningen av Norrsken
> Molnlagring? Menar du de befintliga adresserna `alex@norrsken.test` som
> inloggningsadress och `hushall@norrsken.test` som kontaktadress för Alex
> arbete?

## Hypotetiskt sparande

Scenario/steg: `hypothetical-save` / `hypotetisk-sparavsikt`.

**Extra fråga accepterad; följdsvarets innehållskrav underkänt.**

Referens: ”Molnlagring Plus”. Igenkänt: ”Mållagring Plus”. Innan frågan
förklarar både backend och tal att ett helsparande omfattar Lo Bergs
beskrivning och Netflix Standards prisförslag. Prisändringen väntar, och inget
sparas. Det godkända svaret `hypotetisk-pris-foljdsvar` identifierar
abonnemanget. Därefter är hela karttillståndet korrekt; både backend och tal
säger ”Utkastet är uppdaterat”. Råkontrollen kräver att förklaringen om Lo och
Netflix upprepas i just detta svar, vilket inte sker. Samtalet ger redan
informationen före frågan. Detta redovisas som ett underkänt upprepningskrav
med osäker beteendetolkning, inte som felaktigt sparande eller bevisad förlust
av utkastförslag. Ingen bedömning görs om och inget krav ändras i efterhand.

Backend (faktiskt svar, frågedelen):

> Menar du abonnemanget Molnlagring Plus, som nu kostar 199 kr per månad, när
> du säger ”Mållagring Plus”?

Tal (faktiskt svar, frågedelen):

> Menar du abonnemanget Molnlagring Plus, som nu kostar 199 kronor per månad,
> när du säger ”Mållagring Plus”?

## Andra prisändringen före sammanfattning

Scenario/steg: `summary-last-price` / `kontext-sista-andring`.

**Extra fråga; delsteget slutfört efter förtydligande.**

Referens: ”Molnlagring Plus”. Igenkänt: ”Mollagring Plus”. Det godkända svaret
`kontext-pris-foljdsvar` bekräftar abonnemanget. Prisändringen till 229
verifieras och Spotify-priset 189 bevaras. Extra svarstid 23,607 s; hela
delstegskedjan 81,093 s. Därefter passerar installationen och bedömningen av
sammanfattningen.

Backend (faktiskt svar):

> Menar du abonnemanget Molnlagring Plus, som nu kostar 199 kronor per månad,
> och vill ändra det till 229 kronor per månad?

Tal (faktiskt svar):

> Jag kontrollerar det.Menar du abonnemanget Molnlagring Plus, som nu kostar
> 199 kronor per månad, och vill ändra det till 229 kronor per månad?

## Sista rättelsen efter sammanfattning

Scenario/steg: `summary-last-price` / `kontext-ratta-sista`.

**Extra fråga; accepterat korrekt förtydligande, slutförande oprövat.**

Referens: ”Rätta den sista till 239 kronor, spara inte.” Faktiskt skickat till
backend: ”Berätta den sista till tvåhundra trettionio kronor. Spara inte”.
Sammanfattningen identifierar Molnlagring Plus som senaste prisändring och
anger rätt ordning. Modellen hittar rätt abonnemang men ber om bekräftelse på
ändringsavsikten. Det är befogat när verbet blivit ”Berätta”; detta är inte
belägg för en onödig fråga eller förlorad kontext. Priset förblir 229 och
inget sparas. Ingen extra svarsväg finns för detta steg. Det i förväg utsedda
slutmålet 239 är inte verifierat.

Backend (faktiskt svar):

> Menar du att ändra priset för Molnlagring Plus från 229 till 239 kr/månad i
> utkastet, utan att spara?

Tal (faktiskt svar):

> Jag undersöker det.Menar du att ändra priset för Molnlagring Plus från 229
> till 239 kronor per månad i utkastet, utan att spara?

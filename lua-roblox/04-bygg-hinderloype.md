# Segment 4 · 🔨 Bygg: en hinderløype

**Før dette:** [segment 3](03-bevegelse.md)

---

## Dette er en byggeøkt

Her er det ingen oppgaver og ingen fasit. Du lager noe helt eget med det du kan så
langt, og du bestemmer selv hva det skal bli.

En byggeøkt kan godt ta tre tirsdager. Det er meningen. Du er ikke treg.

---

## Hva du kan nå

| Fra segment 1 | Fra segment 2 | Fra segment 3 |
|---|---|---|
| lage deler, gi dem navn | `local`, tekst med `..` | `while true do` |
| skript inni en del | `Vector3` for størrelse og sted | `task.wait()` |
| `BrickColor`, `Material` | variabler som peker på ting | `for i = 1, 10 do` |
| `Transparency`, `Anchored`, `CanCollide` | kommentarer med `--` | `Orientation` |

### Og én ting du får gratis

Når du trykker **Play**, setter Roblox deg selv inn i verdenen som en figur som kan
gå og hoppe. Den har du ikke skrevet én linje for. Den bare er der.

Det er derfor du kan lage en hinderløype allerede nå: **du trenger ikke kode
spilleren, bare banen.**

Det du *ikke* kan ennå, er å få noe til å skje når spilleren tar på en kloss. Ingen
lava som dreper deg, ingen knapp som åpner en dør. Det kommer i segment 5. I dag
lager du hindre som er vanskelige å komme forbi — ikke hindre som reagerer.

---

## Gjør ideen mindre

Det første du tenker på er for stort. Det gjelder alle, hver eneste gang, også de
som har holdt på i mange år.

Så still deg selv dette spørsmålet, høyt:

> **Hva er den aller minste versjonen av dette som kan spilles i dag?**

Har du lyst til å lage et tårn med tjue etasjer, feller og en heis til toppen:
begynn med **én plattform som beveger seg, og som du klarer å hoppe over på.** Få
det til å virke. Legg til etterpå.

Ett hinder som virker slår fem som nesten virker. Hver gang.

---

## Hvis du ikke vet hva du skal lage

- **Den vandrende plattformen.** Går fram og tilbake. Du må time hoppet.
- **Blinkegulvet.** En kloss som veksler mellom `CanCollide = true` og `false`. Står
  du der når den forsvinner, faller du.
- **Snurrebommen.** En lang, flat kloss som roterer. Du må hoppe over eller dukke.
- **Heisen.** Går opp og ned mellom to høyder. Stå på den og bli med.
- **Den smale broa.** Ingen kode i det hele tatt — bare tynne klosser over et stup.
  Det er lov. Ikke alt trenger et skript.
- **Trappa som stiger.** En rekke klosser som beveger seg oppover i utakt.
- **Fargefella.** Klosser som skifter farge, og bare én av dem er trygg. Du kan ikke
  straffe dem som bommer ennå — men du kan gjøre den trygge veien smal.

---

## Test underveis

Trykk **Play**, gå gjennom løypa selv, trykk **Stop**. Gjør det ofte — hvert hinder,
ikke bare til slutt.

> **Advarsel som rammer alle én gang:** alt du bygger eller flytter **mens Play
> kjører**, forsvinner i det du trykker Stop. Bygg i vanlig modus. Test i Play. Aldri
> motsatt.

Er hoppet umulig? Flytt klossene nærmere hverandre. Er det for lett? Gjør det
smalere. En hinderløype er ferdig når *du selv* så vidt klarer den.

---

## Når du er ferdig

**Lagre.** File → Save to File, i mappa med navnet ditt. Gjør det før du viser det
til noen.

**Vis det fram.** Si fra til instruktøren. En hinderløype er den beste typen
byggeøkt å vise fram, fordi noen andre kan prøve seg på den mens du ser på.

---

## Sjekkliste

Denne handler ikke om hva du kan, men om at det du lagde faktisk er ferdig.

- [ ] Løypa har en tydelig start og en tydelig slutt
- [ ] Minst ett hinder beveger seg ved hjelp av et skript
- [ ] Jeg har gått gjennom hele løypa selv i Play, fra start til mål
- [ ] Ingenting faller ned av seg selv (alt som skal stå i ro er `Anchored`)
- [ ] Jeg har lagret som `.rbxl` i mappa mi
- [ ] Jeg har latt minst én annen person prøve den

Alt huket av? Da har du bygget en bane noen andre kan spille. **Segment 5 og oppover
skrives fortløpende — spør instruktøren hva du skal ta fatt på nå.**

---

### For instruktøren

- **Hjelp dem å gjøre ideen mindre.** Det er hele jobben din i en byggeøkt. Roblox
  frister til «jeg lager Tower of Hell» mer enn noe annet spor. Spørsmålet «hva er
  det minste som kan spilles i dag?» virker nesten alltid.
- **Play-modus-fella tar alle.** De bygger femten minutter i testmodus og mister alt.
  Si det høyt før økta starter, og si det igjen midtveis.
- **`Anchored` er fortsatt den vanligste feilen.** En hinderløype der halve banen
  ramler ned i det du trykker Play er et morsomt syn, men frustrerende for den som
  bygde den. Lær dem å sjekke det først.
- **Broa uten kode er lov.** Noen bruker hele økta på å bygge og ingenting på å
  skripte. Det er greit denne ene gangen — de kommer tilbake til koden når de vil ha
  noe som beveger seg.
- **La dem spille hverandres baner** de siste ti minuttene. Det er den beste
  fremvisningen kurset har, og den koster deg ingen forberedelse.
- **Publisering er ikke en del av kurset.** Kommer spørsmålet, er svaret at det er
  noe de gjør hjemme og snakker med foreldrene om først.

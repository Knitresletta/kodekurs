# Segment 3 · Få noe til å bevege seg

**Før dette:** [segment 2](02-variabler.md)

---

## Ideen

Til nå har skriptene dine kjørt én gang: endre farge, ferdig. Endre størrelse,
ferdig.

Men noe som **beveger seg** kan ikke endres én gang. Det må endres litt, om og om
igjen, mange ganger i sekundet. Det er hele hemmeligheten bak all bevegelse i alle
spill som finnes.

Så du trenger en måte å si «gjør dette igjen og igjen» på.

---

## Prøv selv

### Løkka

```lua
local del = script.Parent
del.Anchored = true

while true do
    del.Position = del.Position + Vector3.new(0, 0.1, 0)
    task.wait()
end
```

Trykk Play. Klossen stiger sakte opp mot himmelen.

Linje for linje:

- `while true do` betyr «så lenge dette er sant, gjenta det som står under». Og
  `true` er alltid sant, så den gjentar for alltid.
- `del.Position + Vector3.new(0, 0.1, 0)` er posisjonen den har nå, pluss litt oppover.
- `task.wait()` venter ett bilde — omtrent 1/60 sekund.
- `end` markerer hvor løkka slutter.

Du får den ordentlige gjennomgangen av løkker i segment 7. Her bruker du den som et
verktøy, akkurat som du bruker en skrutrekker uten å kunne alt om stål.

### `task.wait()` er ikke valgfri

Fjern `task.wait()`-linja med vilje og trykk Play.

Studio henger. Etter noen sekunder får du en feilmelding om at skriptet brukte for
lang tid.

Det som skjedde er at løkka gikk millioner av ganger i sekundet og aldri ga slipp,
så Roblox ikke rakk å tegne noe på skjermen. **En løkke uten `wait` er den ene måten
du kan låse maskinen på i dette sporet.** Nå har du gjort det med vilje, så du kjenner
det igjen når det skjer ved et uhell.

Sett linja tilbake.

### Fart

Endre `0.1` til `1`. Klossen suser. Endre den til `0.01`. Den kryper.

Du kan også vente lenger mellom hvert steg:

```lua
task.wait(0.5)
```

Da flytter den seg i tydelige hopp i stedet for jevnt. Jevn bevegelse = små steg og
kort venting.

### Fram og tilbake

```lua
local del = script.Parent
del.Anchored = true

while true do
    del.Position = del.Position + Vector3.new(0, 5, 0)
    task.wait(1)
    del.Position = del.Position - Vector3.new(0, 5, 0)
    task.wait(1)
end
```

En heis. Eller en felle.

### Et bestemt antall ganger

Skal noe skje ti ganger og så stoppe, bruker du `for` i stedet:

```lua
local del = script.Parent
del.Anchored = true

for i = 1, 10 do
    del.Position = del.Position + Vector3.new(0, 1, 0)
    print(i)
    task.wait(0.2)
end

print("Ferdig!")
```

`i` teller oppover mens løkka går. Se i Output.

**Lua teller fra 1.** `for i = 1, 10` kjører ti ganger, og `i` er 1, 2, 3 … 10.
Python teller fra 0. Veksler du mellom de to sporene, går du i den fella minst én
gang — nå vet du det på forhånd.

Legg merke til at `print("Ferdig!")` faktisk kjøres. Det ville aldri skjedd etter en
`while true do`.

### Bevegelse er ikke bare posisjon

Alt som er et tall kan endres i en løkke:

```lua
local del = script.Parent

while true do
    del.BrickColor = BrickColor.random()
    task.wait(0.5)
end
```

Eller få den til å snurre:

```lua
while true do
    del.Orientation = del.Orientation + Vector3.new(0, 5, 0)
    task.wait()
end
```

---

## Oppgaver

### 🟢 Lett

1. Få klossen til å stige opp for alltid.
2. Få den til å bevege seg sidelengs i stedet for oppover.
3. Lag én versjon som beveger seg dobbelt så fort, og én som er halvparten så treg.

### 🔵 Vanlig

4. Lag en heis som går opp og ned mellom to høyder, om og om igjen.
5. Lag en kloss som blinker: helt synlig, helt usynlig, om og om igjen.
6. Lag en kloss som stiger ti hakk og så stopper for godt. Skriv ut «Ferdig!»
   etterpå, og sjekk at det faktisk kommer i Output.

### 🟣 Strekk

7. Lag en kloss som snurrer rundt sin egen akse mens den beveger seg sidelengs.
8. Lag to klosser med hvert sitt skript, som beveger seg i motsatt retning av
   hverandre samtidig.
9. Bruk en `for`-løkke til å få klossen til å bli gradvis gjennomsiktig — fra helt
   synlig til helt borte, i ti steg.

---

## Sjekkliste

- [ ] Jeg har fått en kloss til å bevege seg med `while true do`
- [ ] Jeg vet hvorfor `task.wait()` må være der
- [ ] Jeg har hengt Studio med vilje én gang, og vet hvordan det ser ut
- [ ] Jeg kan styre farten på noe som beveger seg
- [ ] Jeg vet forskjellen på `while true do` og `for i = 1, 10 do`
- [ ] Jeg vet at Lua teller fra 1

Alt huket av? **Da tar du [segment 4](04-bygg-hinderloype.md) — den første byggeøkta.**

---

### For instruktøren

- **Alle henger Studio én gang.** Det er ufarlig og lærerikt, og oppgaven ber dem
  gjøre det med vilje. Er de redde for å ødelegge noe, si at det verste som skjer er
  at de må trykke Stop.
- **`Anchored = true` må med**, ellers slåss fysikkmotoren mot koden og klossen
  oppfører seg tilsynelatende tilfeldig. Det er den vanligste «men jeg gjorde jo alt
  riktig»-en i segmentet.
- **Løkka introduseres som verktøy, ikke som tema.** Ikke undervis `while` og `for`
  grundig her — segment 7 gjør den jobben. Får de noe til å bevege seg, er målet
  nådd.
- **Lua teller fra 1** står i konseptkartet som den store snublesteinen mellom
  sporene. Dette er stedet å si det høyt, mens `print(i)` står på skjermen og viser
  det.
- **Kobling til Scratch:** dette er samme konsept som `gjenta for alltid` i
  Scratch-segment 3. Har du noen som kjenner Scratch, spar deg forklaringen og bare
  si det.
- **Den som blir fort ferdig** kan sendes rett på oppgave 7 eller på byggeøkta. Ikke
  hold dem igjen.

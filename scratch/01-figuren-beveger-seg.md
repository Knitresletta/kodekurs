# Segment 1 · Figuren beveger seg

**Før dette:** ingenting. Dette er starten.
**Du trenger:** Scratch åpen i nettleseren — [scratch.mit.edu](https://scratch.mit.edu), trykk **Lag**.

---

## Ideen

I Scratch skriver du ikke kode. Du drar blokker og henger dem sammen til en stabel.

En blokk er én ordre. Stabelen kjøres ovenfra og ned, én blokk om gangen — akkurat
som en oppskrift.

Men ingenting skjer av seg selv. Øverst må det sitte en **hatt** som sier *når*
stabelen skal kjøre. Uten hatt ligger den bare der.

---

## Prøv selv

Katten står midt på scenen. Bygg denne stabelen:

```
når [grønt flagg] klikkes
gå (10) steg
```

Hattblokken ligger under **Hendelser** (gul). `gå (10) steg` ligger under
**Bevegelse** (blå). Dra den under hatten til den klikker på plass.

Trykk på det grønne flagget over scenen. Katten flyttet seg litt. Trykk igjen. Og
igjen. Like langt hver gang.

### Blokken må henge fast

Dra `gå (10) steg` litt bort, så den ligger for seg selv. Trykk flagget nå.

Ingenting skjer.

**Dette er det viktigste i hele segmentet.** Scratch sier aldri fra at noe er galt.
Det finnes ingen røde feilmeldinger her. Den bare gjør ingenting, og lar deg finne
ut av det selv.

Så når noe ikke virker, er første spørsmål alltid: *henger blokkene sammen?*

Du kan trykke rett på en løs stabel for å kjøre den uten flagget. Prøv det — da ser
du at blokken virker fint, den ble bare aldri startet.

### Vent, så du rekker å se det

Heng på flere blokker:

```
når [grønt flagg] klikkes
gå (100) steg
snu høyre (90) grader
gå (100) steg
```

Trykk flagget. Katten er plutselig et helt annet sted, og du så aldri at den snudde.

Datamaskinen er for rask. Legg inn pauser — `vent (1) sekunder` ligger under
**Kontroll** (oransje):

```
når [grønt flagg] klikkes
gå (100) steg
vent (1) sekunder
snu høyre (90) grader
vent (1) sekunder
gå (100) steg
```

Nå ser du hvert steg. **Lurer du på hva programmet ditt egentlig gjør, legg inn vent.**

### Start alltid på samme sted

Trykk flagget to ganger på rad. Andre gang begynner katten der den sluttet.

Send den hjem først. `gå til x: (0) y: (0)` og `pek i retning (90)` ligger begge
under **Bevegelse**:

```
når [grønt flagg] klikkes
gå til x: (0) y: (0)
pek i retning (90)
gå (100) steg
```

Scenen er et rutenett. `x` er bortover, fra −240 til 240. `y` er opp og ned, fra
−180 til 180. Midten er `x: 0  y: 0`.

### Gli i stedet for å hoppe

```
gli (1) sekunder til x: (150) y: (0)
```

Samme flytting, men du ser den skje. `gå` hopper. `gli` beveger seg.

---

## Oppgaver

### 🟢 Lett

1. Få katten til å gå tvers over scenen på ett trykk på flagget.
2. Få den til å gå oppover i stedet for bortover.
3. Send katten til tre forskjellige hjørner med `gli`, med ett sekund mellom hvert.

### 🔵 Vanlig

4. Få katten til å gå en firkant: fram, snu, fram, snu, fram, snu, fram. Legg inn
   `vent` så du ser det skje.
5. Sørg for at katten alltid begynner samme sted og samme vei, uansett hvor mange
   ganger du trykker flagget.
6. Lag en patrulje: katten glir bort til høyre kant, venter, og glir tilbake.

### 🟣 Strekk

7. Få katten til å gå en trekant. Den snur ikke 60 grader — prøv deg fram til du
   finner tallet.
8. Bruk bare `gli`-blokker til å få katten til å tegne den første bokstaven i navnet
   ditt med bevegelsen sin.
9. Finn ut hva som skjer med `gå (-50) steg`. Hva betyr det negative tallet?

---

## Lagre det du har laget

**Fil → Lagre på datamaskinen.** Du får en fil som slutter på `.sb3`. Legg den i
mappa med navnet ditt.

Neste gang: **Fil → Last opp fra datamaskinen**, og velg fila di.

---

## Sjekkliste

- [ ] Jeg har kjørt en stabel ved å trykke på det grønne flagget
- [ ] Jeg vet at blokker må henge fast for å bli med
- [ ] Jeg vet hvorfor `vent` er nyttig
- [ ] Jeg får figuren til å starte samme sted hver gang
- [ ] Jeg har lagret prosjektet mitt som en `.sb3`-fil

Alt huket av? **Da tar du [segment 2](02-lyd-og-utseende.md).**

---

### For instruktøren

- **«Det skjedde ingenting»** har nesten alltid én av to årsaker: blokken henger ikke
  fast, eller det gikk for fort til å se. Lær dem å sjekke i den rekkefølgen, så
  løser de det selv neste gang.
- **Scratch har ingen feilmeldinger.** Det er sporets største fordel og største felle
  samtidig. Der Python-deltakerne lærer å lese rød tekst, må Scratch-deltakerne lære
  å *lete*. Si det høyt — det er en ferdighet, ikke en mangel.
- **Oppgave 7** krever 120 grader, ikke 60. La dem prøve seg fram. Det er den første
  ekte tenkeoppgaven i sporet.
- **Ti minutter på å bytte figur og bakgrunn** er ikke bortkastet den første
  tirsdagen. La det skje — segment 2 handler om nettopp det.
- **Lagring er det som ryker.** På delte maskiner er et prosjekt som ikke er lagret
  til fil, borte. Minn dem på det de siste fem minuttene, sammen med fremdriftsloggen.

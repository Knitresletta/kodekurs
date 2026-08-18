# Segment 3 · Gjenta

**Før dette:** [segment 2](02-lyd-og-utseende.md)

---

## Ideen

I forrige segment dro du fire blokker for å bytte drakt fire ganger. Ville du hatt
hundre, måtte du dratt hundre blokker.

Det er feil person som gjør det kjedelige arbeidet. Datamaskinen er god til å gjenta
ting. Du er ikke det.

---

## Prøv selv

### Gjenta et bestemt antall ganger

`gjenta (10)` ligger under **Kontroll** (oransje). Den ser annerledes ut enn de andre
blokkene — den har en **munn** som blokker skal ligge inni.

Husker du firkanten fra segment 1?

```
når [grønt flagg] klikkes
gå til x: (0) y: (0)
pek i retning (90)
gjenta (4)
    gå (100) steg
    snu høyre (90) grader
```

Sju blokker ble til fem. Og vil du ha en åttekant i stedet, endrer du to tall.

**Dra blokkene INN i munnen, ikke under.** Slipper du dem litt for lavt, havner de
under løkka i stedet for inni, og da kjøres de bare én gang. Se etter at blokkene
ligger inneklemt.

### Den gående katten, på ordentlig

```
når [grønt flagg] klikkes
gjenta (10)
    neste drakt
    vent (0.2) sekunder
```

Fire blokker som gjør det åtte gjorde sist. Vil du at den skal gå lenger, bytter du
`10` til `50`.

### Gjenta for alltid

```
når [grønt flagg] klikkes
gjenta for alltid
    gå (5) steg
    hvis på kanten, snu
```

Katten går fram og tilbake til du trykker på det røde stoppskiltet.

Se nøye på `gjenta for alltid`-blokken: **den har ingen knast under seg.** Ingenting
kan henges under den. Det er ikke en feil — Scratch forteller deg noe. En løkke som
aldri slutter kommer aldri til det som står etterpå, så det ville vært meningsløst å
tillate det.

`gjenta (10)` har knast under. Den blir ferdig, og så fortsetter programmet.

### Løkke inni løkke

En løkke kan ligge inni en annen løkke:

```
når [grønt flagg] klikkes
gjenta (6)
    gjenta (4)
        gå (60) steg
        snu høyre (90) grader
    snu høyre (60) grader
```

Den indre løkka tegner en firkant. Den ytre gjør det seks ganger, og snur litt
mellom hver. Sett på pennen, så får du et mønster.

---

## Oppgaver

### 🟢 Lett

1. Lag firkanten fra segment 1 på nytt, men med `gjenta`. Tell hvor mange blokker du
   sparte.
2. Få katten til å gå over hele skjermen med `gjenta` i stedet for én lang `gå`.
3. Få den til å telle til ti med `si`, ett tall i sekundet.

### 🔵 Vanlig

4. Lag en katt som spretter fram og tilbake mellom kantene i det uendelige.
5. Lag en figur som blinker: `skjul`, vent litt, `vis`, vent litt — om og om igjen.
6. Få katten til å gå en trapp: bortover, oppover, bortover, oppover. Bruk `gjenta`.

### 🟣 Strekk

7. `gjenta (36)` med `gå (5) steg` og `snu høyre (10) grader` inni. Hva tegner
   katten? Regn ut hvorfor før du trykker på flagget.
8. Lag en stjerne. Du trenger et annet tall enn 90 i snu-blokken, og du må gjenta
   flere ganger enn fire.
9. Legg en `gjenta for alltid` inni en `gjenta (10)`. Hva skjer med de ni siste
   rundene? Forklar hvorfor.

---

## Sjekkliste

- [ ] Jeg kan legge blokker inni en `gjenta`-blokk
- [ ] Jeg vet forskjellen på `gjenta (10)` og `gjenta for alltid`
- [ ] Jeg vet hvorfor `gjenta for alltid` ikke har knast under seg
- [ ] Jeg har stoppet et program med det røde stoppskiltet
- [ ] Jeg har hatt en løkke inni en annen løkke

Alt huket av? **Da tar du [segment 4](04-bygg-animasjon.md) — den første byggeøkta.**

---

### For instruktøren

- **Å dra blokken inn i munnen** er en motorisk ferdighet, ikke en faglig. De yngste
  bommer om og om igjen, og det ser ut som de ikke forstår løkka. Det gjør de.
  Zoom inn med `+`-knappen nederst, så blir treffområdet større.
- **Oppgave 7 er wow-øyeblikket** i hele Scratch-sporet. 36 × 10 = 360, og katten
  tegner en sirkel. Den bør vises fram i en felles åpning — den treffer alle nivåer.
- **Ingen knast under `gjenta for alltid`** er verdt å peke på fysisk. Scratch er
  designet så feil ikke *kan* bygges, og dette er det tydeligste eksempelet.
- **Kobling til Python:** dette er samme konsept som `for` i Python-segment 9. Har du
  noen som skal bytte spor, er dette raden i konseptkartet de lander på.
- **Oppgave 9** avslører om de har skjønt det. Svarer de «de ni siste rundene skjer
  aldri», har de forstått løkker bedre enn de tror.

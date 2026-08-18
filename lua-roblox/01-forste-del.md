# Segment 1 · Din første del

**Før dette:** ingenting. Dette er starten.
**Du trenger:** Roblox Studio, innlogget med klubbkontoen. Åpne klubbens startfil.

---

## Ideen

I de fleste programmeringskurs begynner du med en tom skjerm.

Ikke her. I Roblox finnes verdenen allerede — bakken, himmelen, lyset. Du skriver
ikke kode for å lage noe av ingenting. Du skriver kode for å **endre noe som
allerede er der**.

Derfor må du vite to ting før du kan skrive én eneste linje: hvor tingen din er, og
hvordan skriptet finner den.

> Roblox Studio bytter utseende med jevne mellomrom. Finner du ikke en knapp der det
> står her, er det verktøyet som har flyttet på seg — ikke du som gjør feil. Spør
> instruktøren.

---

## Prøv selv

### Lag en del

I **Home**-fanen, trykk **Part**. En grå kloss dukker opp i verdenen.

Se i **Explorer** på høyre side. Der ligger alt som finnes, som en mappestruktur.
Klossen din ligger under **Workspace** og heter **Part**.

Dobbeltklikk på navnet og kall den `Klossen`.

### Legg et skript inni delen

Hold musa over `Klossen` i Explorer. Det dukker opp en **+**. Trykk på den og velg
**Script**.

Nå ligger det et skript *inni* klossen. Studio har allerede skrevet én linje:

```lua
print("Hello world!")
```

### Kjør det

Trykk **Play**. Se i **Output**-vinduet nederst — der står `Hello world!`.

Ser du ikke Output? **View**-fanen → **Output**.

Trykk **Stop** for å komme tilbake.

`print` er ikke poenget i Roblox slik det er i Python. Her er det et feilsøkings-
verktøy: en måte å spørre «kom programmet hit?» og «hva ligger egentlig i denne?».
Du kommer til å bruke det hele tiden, men aldri som hovedsaken.

### Få skriptet til å finne klossen

Slett linja som var der, og skriv:

```lua
local del = script.Parent
print(del.Name)
```

Trykk Play. Output sier `Klossen`.

`script` betyr skriptet selv. `.Parent` betyr tingen det ligger inni. Siden skriptet
ligger inni klossen, er `script.Parent` klossen.

### Bytt farge

```lua
local del = script.Parent
del.BrickColor = BrickColor.new("Really red")
```

Play. Klossen er rød.

Fargene har navn, ikke tall: `"Bright blue"`, `"Lime green"`, `"Really black"`,
`"Institutional white"`. Hele lista finner du ved å klikke på klossen og åpne
**BrickColor** i **Properties**.

### Flere egenskaper

En del har mange egenskaper, og de settes alle på samme måte: `del.Noe = verdi`.

```lua
local del = script.Parent

del.BrickColor = BrickColor.new("Bright blue")
del.Material = Enum.Material.Neon
del.Transparency = 0.5
del.Anchored = true
```

**`Anchored` er den viktigste av dem.** En del som ikke er forankret faller ned og
blir borte i det du trykker Play. Har klossen din forsvunnet, er det nesten alltid
dette.

### «Men jeg kan jo bare klikke»

Ja. Du kan sette farge, størrelse og alt annet i Properties-panelet uten å skrive én
linje kode. Det er et helt rimelig spørsmål å stille.

To grunner til å skrive det som kode likevel:

1. **Kode kan endre ting mens spillet kjører.** Properties setter fargen én gang.
   Kode kan bytte den hvert sekund, eller når noen tar på klossen. Det kommer i
   segment 3.
2. **Kode kan endre hundre deler samtidig.** Du klikker ikke hundre klosser.

### Når det går galt

Skriv dette med vilje og trykk Play:

```lua
local del = script.Parent
del.BrickColour = BrickColor.new("Really red")
```

Rød tekst i Output. Den sier at `BrickColour` ikke finnes — for det heter
`BrickColor`, med amerikansk stavemåte.

**Feilmeldingen sier hvilken linje det gjelder.** Dobbeltklikk på den røde teksten,
så hopper Studio rett dit. Les den siste linja først. Den er ikke kjeft.

---

## Oppgaver

### 🟢 Lett

1. Gjør klossen til yndlingsfargen din.
2. Gjør den halvveis gjennomsiktig.
3. Gi klossen et nytt navn i Explorer, og få skriptet til å skrive ut navnet.

### 🔵 Vanlig

4. Lag en kloss som lyser. (Hint: `Material` og en sterk farge.)
5. Lag en kloss som er helt usynlig, men fortsatt er der.
6. Lag to klosser med hvert sitt skript, i hver sin farge.

### 🟣 Strekk

7. Sett `Anchored` til `false` og trykk Play. Forklar hva som skjer og hvorfor.
8. Finn `CanCollide` i Properties. Lag en kloss du kan gå tvers gjennom.
9. Bruk `print` til å skrive ut hvilken farge klossen har **før** du endrer den.
   (Hint: du må printe før linja som setter den.)

---

## Lagre det du har laget

**File → Save to File.** Du får en fil som slutter på `.rbxl`. Legg den i mappa med
navnet ditt.

Neste gang: **File → Open from File.**

---

## Sjekkliste

- [ ] Jeg har laget en del og gitt den et navn
- [ ] Jeg har lagt et skript inni delen
- [ ] Jeg vet hva `script.Parent` betyr
- [ ] Jeg har endret minst tre egenskaper med kode
- [ ] Jeg vet hva `Anchored` gjør, og hvorfor deler forsvinner uten den
- [ ] Jeg har fått en rød feilmelding, lest den, og funnet linja

Alt huket av? **Da tar du [segment 2](02-variabler.md).**

---

### For instruktøren

- **Første tirsdag går til oppsett.** Innlogging, Studio som laster, og «hvor ble
  klossen min av». Det er en fullgod første tirsdag. Bruk klubbens startfil så
  slipper de å møte et tomt Studio.
- **Den forsvunne klossen er `Anchored`.** Det kommer til å skje for alle. La det
  skje én gang før du sier det — det sitter bedre.
- **Skriptet må ligge inni delen.** Legger de det i Workspace ved siden av, peker
  `script.Parent` på Workspace og ingenting virker. Sjekk Explorer først når noe er
  rart.
- **Endringer gjort mens Play kjører forsvinner.** De kommer til å bygge noe fint i
  testmodus og miste alt når de trykker Stop. Si det høyt før det skjer.
- **«Kan jeg ikke bare klikke?»** er et smart spørsmål, ikke motstand. Svaret står i
  teksten — ta det på alvor, for det er hele begrunnelsen for sporet.
- **`print` er verktøy, ikke mål.** Ikke bygg oppgaver rundt det. I dette sporet er
  det stillaset, ikke huset.

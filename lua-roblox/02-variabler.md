# Segment 2 · Variabler

**Før dette:** [segment 1](01-forste-del.md)

---

## Ideen

En variabel er en boks du legger noe i, og som du gir et navn. Etterpå bruker du
navnet i stedet for innholdet.

Du har allerede brukt én. `local del = script.Parent` er en variabel som heter `del`.

Men her er det en vri du ikke får i andre språk: noen av boksene dine inneholder
**ting som finnes i verdenen**, ikke bare verdier. `del` er ikke en kopi av klossen.
Det *er* klossen.

---

## Prøv selv

### Lage en variabel

```lua
local navn = "Mia"
local alder = 12
local erKul = true

print(navn)
print(alder)
```

`local` foran betyr «denne boksen hører til her». Du kan droppe ordet og det virker
likevel — men ikke gjør det. I større programmer lager det rot som er vondt å finne.
Skriv `local` hver gang, så slipper du å tenke på det.

### Endre verdien

```lua
local poeng = 0
poeng = poeng + 10
print(poeng)
```

Les den midterste linja fra høyre: «regn ut `poeng + 10`, og legg svaret tilbake i
`poeng`».

Kommer du fra Python: **Lua har ikke `+=`.** Du må skrive det ut i full lengde.

### Sette tekst sammen

```lua
local navn = "Mia"
print("Hei " .. navn .. "!")
```

To punktum. Ikke pluss.

I Lua er `+` bare for tall. Prøver du `"Hei " + navn`, får du en feilmelding.
Dette er den vanligste feilen for alle som kommer fra et annet språk, og du kommer
til å gjøre den minst én gang.

### Bokser som inneholder ting

```lua
local del = script.Parent
local farge = "Bright blue"

del.BrickColor = BrickColor.new(farge)
del.Transparency = 0.3
```

`farge` inneholder tekst. `del` inneholder selve klossen.

Bevis det for deg selv: endre `del.Transparency`, trykk Play, og se at klossen i
verdenen faktisk ble gjennomsiktig. Boksen `del` peker på den ekte tingen.

### Tre tall om gangen: Vector3

Størrelse og posisjon trenger tre tall — bredde, høyde og dybde. De pakkes sammen i
en `Vector3`:

```lua
local del = script.Parent

del.Size = Vector3.new(4, 1, 8)
del.Position = Vector3.new(0, 10, 0)
```

Rekkefølgen er alltid **(X, Y, Z)**. I Roblox er **Y opp**. X og Z er bortover langs
bakken.

Sett tallene i variabler, så blir det lettere å justere:

```lua
local del = script.Parent
local hoyde = 15

del.Position = Vector3.new(0, hoyde, 0)
```

Nå endrer du ett tall øverst i stedet for å lete i koden.

### Navn på variabler

```lua
local antallLiv = 3       -- bra
local al = 3              -- dårlig, hva betyr al?
local antall liv = 3      -- feil, mellomrom er ikke lov
local 3liv = 3            -- feil, kan ikke starte med tall
```

Alt etter `--` er en kommentar. Lua leser det ikke — det er en beskjed til deg selv
og til den som leser koden din senere.

I Lua skriver man `antallLiv` med stor bokstav midt i. I Python skriver man
`antall_liv` med understrek. Begge er riktige, hver i sitt språk. Bytter du spor, er
det bare en vane som skal snus.

---

## Oppgaver

### 🟢 Lett

1. Lag en variabel for farge og en for gjennomsiktighet, og bruk begge på klossen.
2. Skriv ut en hel setning med `..` og minst én variabel inni.
3. Gi klossen en ny størrelse med `Vector3.new`.

### 🔵 Vanlig

4. Lag en kloss som svever femten hakk over bakken. Bruk en variabel for høyden.
5. Lag et skript der du endrer **én** variabel øverst, og tre egenskaper på klossen
   endrer seg som følge av det.
6. Lag en variabel `bredde`, og gi klossen en størrelse som er dobbelt så dyp som
   den er bred.

### 🟣 Strekk

7. Prøv `print("Hei " + navn)` med vilje. Les feilmeldingen, og forklar med egne ord
   hva Lua klager på.
8. Lag en variabel som peker på en **annen** kloss enn den skriptet ligger i.
   (Hint: alt i verdenen ligger under `workspace`.)
9. Kjør `print(typeof(farge))` og `print(typeof(del))`. Hva er forskjellen, og hvorfor
   gir det mening?

---

## Sjekkliste

- [ ] Jeg vet hva `local` gjør, og skriver det hver gang
- [ ] Jeg kan sette sammen tekst med `..`
- [ ] Jeg vet at `+` bare virker på tall i Lua
- [ ] Jeg kan lage en `Vector3` og vet at Y er opp
- [ ] Jeg vet forskjellen på en boks med en verdi i og en boks som peker på en ting
- [ ] Jeg skriver kommentarer med `--`

Alt huket av? **Da tar du [segment 3](03-bevegelse.md).**

---

### For instruktøren

- **`..` i stedet for `+`** er den store snublesteinen i dette segmentet, særlig for
  dem som har vært innom Python eller Scratch. Feilmeldingen er faktisk ganske god —
  få dem til å lese den høyt.
- **`local` glemmes hele tiden, og koden virker likevel.** Nevn det én gang, ikke mas.
  Det er en vane som setter seg av seg selv når programmene blir større.
- **Vector3-rekkefølgen** forvirrer. La dem endre ett tall om gangen og trykke Play
  mellom hver, så ser de hvilken vei hvert tall flytter klossen. Det tar to minutter
  og sparer tjue.
- **camelCase mot snake_case** er verdt å si høyt til dem som veksler mellom sporene.
  Det er ikke en regel Lua håndhever, det er en vane blant folk som skriver Lua.
- **Oppgave 9** er en godbit for den raske. `typeof(del)` gir `Instance` — altså «en
  ting i verdenen». Det er en aha-opplevelse hvis de er modne for den.

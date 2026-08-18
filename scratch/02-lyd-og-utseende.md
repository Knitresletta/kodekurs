# Segment 2 · Lyd og utseende

**Før dette:** [segment 1](01-figuren-beveger-seg.md)

---

## Ideen

En figur kan gjøre mer enn å flytte på seg. Den kan snakke, bytte utseende, spille
lyd og endre størrelse.

Og du er ikke nødt til å ha bare én figur. Flere figurer kan ha hver sine stabler,
og de kjører **samtidig**.

---

## Prøv selv

### Si noe

`si`-blokkene ligger under **Utseende** (lilla):

```
når [grønt flagg] klikkes
si [Hei!] i (2) sekunder
si [Jeg heter Mia]
```

De to er ikke like. `si () i () sekunder` venter til tiden er ute før neste blokk
kjøres. `si ()` går videre med en gang, og snakkeboblen blir stående til noe annet
fjerner den.

Vil du bli kvitt boblen: `si []` med ingenting inni.

### Drakter

Katten har to drakter — to tegninger av seg selv. Bytter du mellom dem, ser det ut
som den går.

```
når [grønt flagg] klikkes
neste drakt
vent (0.2) sekunder
neste drakt
vent (0.2) sekunder
neste drakt
vent (0.2) sekunder
neste drakt
```

Trykk flagget. Katten går.

Merk deg hvor tungvint dette ble. Fire blokker for fire steg. Vil du ha hundre steg,
må du dra hundre blokker. **Det finnes en bedre måte, og den kommer i segment 3.**

Under fanen **Drakter** øverst til venstre kan du tegne dine egne.

### Effekter og størrelse

```
sett størrelse til (150) %
endre [farge] effekt med (25)
skjul
vis
```

Effekter er gøy og lett å rote til. `fjern grafiske effekter` setter alt tilbake —
legg den øverst i stabelen sammen med `gå til x: y:`, så begynner du alltid rent.

### Lyd

Lydblokkene ligger under **Lyd** (rosa). Under fanen **Lyder** kan du hente flere
fra biblioteket.

```
start lyden [Meow]
spill lyden [Meow] til den er ferdig
```

Igjen den samme forskjellen: `start lyden` går videre med en gang, så figuren kan
gå og mjaue samtidig. `spill lyden ... til den er ferdig` står stille og venter.

Det er verdt å kjenne igjen. Mange blokker i Scratch finnes i disse to variantene —
én som venter, og én som ikke gjør det.

### Flere figurer

Trykk på kattehodet nederst til høyre for å legge til en figur til.

Hver figur har **sine egne** stabler. Klikker du på en figur, ser du bare dens
blokker. Den andre figurens blokker er ikke borte — de ligger hos den andre figuren.

Gi begge to hver sin stabel som starter med `når [grønt flagg] klikkes`. Trykk
flagget.

Begge gjør sitt, samtidig. Det er ikke en av gangen. **Scratch kjører flere ting
parallelt**, og det er noe Python-sporet ikke kommer i nærheten av før langt uti.

### Bakgrunn

Nederst til høyre, ved siden av figurene, ligger **Scene**. Der velger du bakgrunn.
Scenen kan ha egne stabler også — men den kan ikke gå eller snu. Den er et rom, ikke
en figur.

---

## Oppgaver

### 🟢 Lett

1. Få katten til å si navnet ditt i to sekunder når du trykker flagget.
2. Få den til å mjaue og bli dobbelt så stor samtidig.
3. Legg til en bakgrunn fra biblioteket.

### 🔵 Vanlig

4. Lag en samtale mellom to figurer. Den ene sier noe, venter, den andre svarer.
   (Hint: du må bruke `vent` på begge for å få dem til å ta tur.)
5. Få katten til å gå over skjermen mens den bytter drakt underveis, så det ser ut
   som den faktisk går.
6. Lag en figur som dukker opp fra ingenting: den starter med `skjul`, venter, og
   `vis`er seg.

### 🟣 Strekk

7. Lag en figur som blir mindre og mindre for hver blokk, helt til den er borte.
8. Bruk `start lyden` og `spill lyden ... til den er ferdig` i samme stabel, og
   finn ut nøyaktig hva forskjellen gjør med rekkefølgen.
9. Lag tre figurer som alle starter på flagget og gjør noe helt forskjellig
   samtidig. Klarer du å få det til å se ut som én scene og ikke tre tilfeldigheter?

---

## Sjekkliste

- [ ] Jeg vet forskjellen på `si ()` og `si () i () sekunder`
- [ ] Jeg har byttet drakt på en figur
- [ ] Jeg vet at hver figur har sine egne blokker
- [ ] Jeg har hatt to figurer i gang samtidig
- [ ] Jeg vet hvordan jeg fjerner grafiske effekter jeg har rotet til

Alt huket av? **Da tar du [segment 3](03-gjenta.md).**

---

### For instruktøren

- **Dette segmentet er der de forsvinner.** Drakter, lyder og effekter er morsomme, og
  en tiåring kan bruke hele timen på å tegne en drakt. Det er greit. De kommer
  tilbake til blokkene av seg selv.
- **«Hvor ble blokkene mine av?»** er nesten alltid at de står på feil figur. Vis dem
  figurlista nederst til høyre én gang, så løser de det selv.
- **Draktbytte-stabelen er med vilje tungvint.** Ikke røp `gjenta`-blokken her. La
  irritasjonen bygge seg opp — segment 3 blir mye bedre når de allerede vet hvorfor
  de trenger den.
- **Vente-mot-ikke-vente** går igjen i hele Scratch. Nevner du mønsteret nå, kjenner
  de det igjen i lyd, i bevegelse og i meldinger senere.
- **Oppgave 4** ser lett ut og er det ikke. To figurer som skal ta tur uten å snakke
  i munnen på hverandre er første gang timing betyr noe. La dem streve litt.

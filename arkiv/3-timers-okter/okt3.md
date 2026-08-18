# Økt 3 – Vilkår (if / else)

## Mål for dagen
- Forstå hva et vilkår er og hvordan datamaskinen "tar beslutninger"
- Bruke `if`, `elif` og `else` til å styre programflyten
- Kombinere vilkår med `and` og `or`

---

## Recap (17:00–17:20)

- Hva er en variabel?
- Hva gjør `input()`?
- Rask oppgave: skriv et program som spør om navn og alder, og lagrer begge i variabler

---

## Leksjon (17:20–18:30)

### Hva er et vilkår?

Et vilkår er et spørsmål som enten er **sant** eller **usant** (True / False).

```python
alder = 16
print(alder >= 18)   # False
print(alder > 10)    # True
```

### Sammenligningsoperatorer

| Operator | Betyr              |
|----------|--------------------|
| `==`     | er lik             |
| `!=`     | er ikke lik        |
| `>`      | større enn         |
| `<`      | mindre enn         |
| `>=`     | større enn eller lik |
| `<=`     | mindre enn eller lik |

### `if` – gjør noe hvis vilkåret er sant

```python
alder = int(input("Hvor gammel er du? "))

if alder >= 18:
    print("Du er myndig!")
```

Merk: **innrykk** (4 mellomrom) er obligatorisk — det er Pythons måte å vise hva som hører til if-en.

### `else` – hva som skjer ellers

```python
if alder >= 18:
    print("Du er myndig!")
else:
    print("Du er ikke myndig ennå.")
```

### `elif` – flere alternativer

```python
if alder < 13:
    print("Barn")
elif alder < 18:
    print("Tenåring")
else:
    print("Voksen")
```

### `and` og `or`

```python
if alder >= 13 and alder <= 19:
    print("Du er i målgruppen for kode-kurset!")

passord = input("Passord: ")
if passord == "hemmelig" or passord == "åpensesam":
    print("Tilgang gitt!")
```

---

## Oppgaver

**1. Alderssjekk**  
Spør om alder. Skriv ut om brukeren er barn (under 13), tenåring (13–19) eller voksen (20+).

**2. Inngangsbillett**  
Spør om alder og om personen har studentkort (`ja`/`nei`). Beregn pris:
- Under 15: 50 kr
- 15–25 med studentkort: 80 kr
- Ellers: 120 kr

**3. Gjetteleken v1**  
La programmet ha et hemmelig tall (f.eks. `7`). Brukeren gjetter. Skriv ut om de gjettet riktig, for høyt eller for lavt.

**4. Bonusoppgave**  
Lag en enkel "pass-code"-sjekker: brukeren får tre forsøk (ikke løkker ennå — bare kopier if-blokken tre ganger) og får melding om de lyktes.

---

## Pause 🍕 (18:30–18:45)

---

## Prosjektarbeid (18:45–19:45)

Bygg videre på gjetteleken eller ett av disse:
- **Quiz**: ett spørsmål, fire alternativer, riktig/feil-tilbakemelding med poeng
- **Personlighetstest**: still tre spørsmål (svar: a/b/c), og vis en "type" basert på svarene
- **Kalkulator**: spør om to tall og en operator (`+`, `-`, `*`, `/`), og vis svaret

---

## Demo og oppsummering (19:45–20:00)

**Nøkkelbegreper:**
- `if` → gjør noe hvis sant
- `elif` → neste alternativ
- `else` → alt annet
- Innrykk er **ikke** valgfritt i Python — det definerer hva som hører til blokken
- `and` / `or` kombinerer vilkår

**Neste gang:** Løkker — da slipper vi å skrive samme kode fem ganger!

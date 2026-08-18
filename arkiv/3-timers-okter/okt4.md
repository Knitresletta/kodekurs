# Økt 4 – Løkker (for / while)

## Mål for dagen
- Forstå hva en løkke er og hvorfor de er nyttige
- Bruke `for`-løkker til å gjenta kode et bestemt antall ganger
- Bruke `while`-løkker til å gjenta kode så lenge et vilkår er sant
- Kombinere løkker med `if` for å lage riktige programmer

---

## Recap (17:00–17:20)

- Hva gjør `if` / `elif` / `else`?
- Hva betyr innrykk i Python?
- Live-oppgave: skriv et program som spør om alder og skriver ut en aldersgruppe

---

## Leksjon (17:20–18:30)

### Problemet løkker løser

Uten løkker:
```python
print("Hei!")
print("Hei!")
print("Hei!")
print("Hei!")
print("Hei!")
```

Med løkke:
```python
for i in range(5):
    print("Hei!")
```

### `for`-løkken

```python
for i in range(5):
    print(i)
# Skriver ut: 0, 1, 2, 3, 4
```

`range(start, stopp, steg)`:

```python
for i in range(1, 11):       # 1 til og med 10
    print(i)

for i in range(0, 20, 2):    # partall: 0, 2, 4, ..., 18
    print(i)

for i in range(10, 0, -1):   # teller ned: 10, 9, ..., 1
    print(i)
```

### Løpe gjennom en tekst

```python
ord = "Python"
for bokstav in ord:
    print(bokstav)
```

### `while`-løkken

Kjøres så lenge et vilkår er sant:

```python
teller = 0
while teller < 5:
    print("Teller:", teller)
    teller += 1   # viktig! ellers kjører løkken for alltid
```

### `while` + input (naturlig bruksområde)

```python
svar = ""
while svar != "quit":
    svar = input("Skriv noe (quit for å avslutte): ")
    print("Du sa:", svar)
print("Ha det!")
```

### Gjetteleken fullversjon

```python
hemmelig = 42
gjett = 0

while gjett != hemmelig:
    gjett = int(input("Gjett et tall: "))
    if gjett < hemmelig:
        print("For lavt!")
    elif gjett > hemmelig:
        print("For høyt!")

print("Riktig! Du klarte det!")
```

### `break` – hopp ut av løkken

```python
while True:
    svar = input("Passord: ")
    if svar == "hemmelig":
        print("Velkommen!")
        break
    print("Feil passord, prøv igjen.")
```

---

## Oppgaver

**1. Telleprogram**  
Skriv et program som teller fra 1 til 100 og skriver ut hvert tall.  
Utvidelse: skriv bare oddetall.

**2. Gangetabellen**  
Spør brukeren om et tall, og skriv ut gangetabellen (1–10) for det tallet.

**3. Gjetteleken med forsøksteller**  
Bygg videre på gjetteleken: tell hvor mange forsøk brukeren brukte og skriv det ut til slutt.

**4. FizzBuzz**  
Skriv ut tallene 1–50. For tall delelig med 3: skriv "Fizz". For tall delelig med 5: skriv "Buzz". For tall delelig med begge: skriv "FizzBuzz".  
*(Tips: `%` er modulo-operator — `10 % 3 == 1`)*

**5. Bonusoppgave**  
Lag et program som tar imot tall fra brukeren (ett om gangen) til de skriver `ferdig`, og deretter skriver ut summen av alle tallene.

---

## Pause 🍕 (18:30–18:45)

---

## Prosjektarbeid (18:45–19:45)

Velg noe å bygge med løkker:
- **Passordbeskyttet program**: maks 3 forsøk, deretter "låst"
- **Multiplikasjonsquiz**: 10 tilfeldige gangestykker, tell riktige svar *(hint: `import random`, `random.randint(1, 10)`)*
- **Pyramide**: skriv ut en tekstpyramide med `*` som vokser for hvert trinn

---

## Demo og oppsummering (19:45–20:00)

**Nøkkelbegreper:**
- `for i in range(n)` → gjenta n ganger
- `while vilkår` → gjenta så lenge vilkåret er sant
- `break` → hopp ut
- Husk å oppdatere variabelen i `while` — ellers uendelig løkke!

**Neste gang:** Funksjoner — da kan vi pakke kode i gjenbrukbare blokker!

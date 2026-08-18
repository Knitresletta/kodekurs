# Økt 6 – Lister og ordbøker

## Mål for dagen
- Lagre mange verdier i én variabel med lister
- Hente ut, legge til og fjerne elementer
- Bruke ordbøker til å koble nøkler og verdier
- Kombinere lister, ordbøker, løkker og funksjoner

---

## Recap (17:00–17:20)

- Hva er en funksjon og hva brukes `return` til?
- Live-oppgave: lag en funksjon `kvadrat(tall)` som returnerer tallet i andre, og bruk den på tallene 1–10

---

## Leksjon (17:20–18:30)

### Lister

En liste er en samling av verdier i én variabel:

```python
favoritter = ["pizza", "koding", "klatring"]
print(favoritter)
print(favoritter[0])   # pizza  (indeks starter på 0!)
print(favoritter[-1])  # klatring  (siste element)
```

### Jobbe med lister

```python
tall = [3, 1, 4, 1, 5, 9]

len(tall)           # antall elementer: 6
tall.append(2)      # legg til på slutten
tall.insert(0, 99)  # sett inn på plass 0
tall.remove(1)      # fjern første forekomst av 1
tall.sort()         # sorter listen
tall.reverse()      # snu listen
```

### Løpe gjennom en liste

```python
dyr = ["hund", "katt", "kanin"]

for dyr_navn in dyr:
    print(dyr_navn)

# Med indeks:
for i in range(len(dyr)):
    print(i, dyr[i])
```

### Liste-metodene du trenger oftest

| Metode             | Gjør                          |
|--------------------|-------------------------------|
| `.append(x)`       | Legg til x bakerst            |
| `.remove(x)`       | Fjern første x                |
| `.pop()`           | Fjern og returner siste element |
| `.sort()`          | Sorter på plass               |
| `len(liste)`       | Antall elementer              |
| `x in liste`       | Sjekk om x er i listen        |

```python
if "katt" in dyr:
    print("Vi har katt!")
```

---

### Ordbøker

En ordbok kobler **nøkler** til **verdier** (som et oppslagsverk):

```python
person = {
    "navn": "Ola",
    "alder": 15,
    "by": "Råholt"
}

print(person["navn"])    # Ola
print(person["alder"])   # 15
```

### Jobbe med ordbøker

```python
person["epost"] = "ola@example.com"   # legg til ny nøkkel
person["alder"] = 16                  # endre eksisterende
del person["by"]                      # slett nøkkel

print(person.keys())     # alle nøkler
print(person.values())   # alle verdier
```

### Løpe gjennom en ordbok

```python
for nøkkel, verdi in person.items():
    print(f"{nøkkel}: {verdi}")
```

### Liste av ordbøker — veldig vanlig mønster

```python
spillere = [
    {"navn": "Ola",  "poeng": 42},
    {"navn": "Kari", "poeng": 67},
    {"navn": "Jon",  "poeng": 31},
]

for spiller in spillere:
    print(f"{spiller['navn']}: {spiller['poeng']} poeng")
```

---

## Oppgaver

**1. Klasse-liste**  
Lag en liste med 5 navn. Skriv ut alle med en `for`-løkke. Legg til ett navn, fjern ett, og skriv ut den oppdaterte listen.

**2. Høyeste tall**  
Lag en liste med 10 tilfeldige tall. Finn og skriv ut det høyeste uten å bruke `max()`.  
*(Hint: en variabel `høyest = 0`, og en `for`-løkke med `if`)*

**3. Telefonbok**  
Lag en ordbok med minst 4 kontakter (navn → telefonnummer).  
Spør brukeren om et navn og skriv ut nummeret — eller "Ikke funnet" hvis det ikke finnes.  
*(Hint: bruk `if navn in telefonbok`)*

**4. Bonusoppgave**  
Lag en liste av ordbøker med minst 5 filmer: `{"tittel": ..., "år": ..., "karakter": ...}`.  
Skriv ut alle filmene med karakter over 8.

---

## Pause 🍕 (18:30–18:45)

---

## Prosjektarbeid (18:45–19:45)

Bygg ett av disse:
- **Huskeliste-app**: legg til, vis og fjern gjøremål fra en liste (løkke + input + if/elif)
- **Enkelt scoreboard**: legg til spillere og poeng i en liste av ordbøker, skriv ut rangert
- **Ordbok-quiz**: lag en ordbok med spørsmål og svar, og kjør en quiz med tilfeldige spørsmål

---

## Demo og oppsummering (19:45–20:00)

**Nøkkelbegreper:**
- Liste `[...]` → ordnet samling, tilgang via indeks (starter på 0)
- Ordbok `{nøkkel: verdi}` → oppslag via nøkkel
- Kombiner med løkker for å jobbe med mange elementer
- Liste av ordbøker = databaserad-lignende struktur

**Neste gang:** Miniprosjekt del 1 — velg ditt eget prosjekt og begynn å bygge!

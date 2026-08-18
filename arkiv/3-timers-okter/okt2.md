# Økt 2 – Variabler og input

## Mål for dagen
- Forstå hva en variabel er og hvorfor vi trenger dem
- Lagre verdier i variabler og bruke dem i programmet
- Ta imot input fra brukeren med `input()`

---

## Recap (17:00–17:20)

- Hva husker dere fra forrige gang?
- Hvem prøvde å kode noe hjemme?
- Rask live-gjennomgang: skriv et `print()`-program sammen

---

## Leksjon (17:20–18:30)

### Hva er en variabel?

En variabel er en "boks" der du lagrer en verdi.  
Du gir boksen et navn, og kan bruke innholdet i resten av programmet.

```python
navn = "Ola"
alder = 15
print("Hei,", navn)
print("Du er", alder, "år gammel")
```

### Typer verdier

| Type       | Eksempel        | Python-navn |
|------------|-----------------|-------------|
| Tekst      | `"Hei"`         | `str`       |
| Heltall    | `42`            | `int`       |
| Desimaltall| `3.14`          | `float`     |
| Sann/usann | `True`, `False` | `bool`      |

```python
by = "Råholt"       # str
innbyggere = 8000   # int
temperatur = 4.5    # float
regner = True       # bool
```

### Regne med variabler

```python
pris = 49
antall = 3
totalt = pris * antall
print("Totalt:", totalt, "kr")
```

### `input()` – hent inn svar fra brukeren

```python
navn = input("Hva heter du? ")
print("Hei,", navn, "!")
```

Programmet stopper og venter på at brukeren skriver noe.

### Viktig: `input()` gir alltid tekst

Hvis du vil bruke svaret som et tall, må du konvertere:

```python
alder = input("Hvor gammel er du? ")
alder = int(alder)   # gjør om tekst til heltall
neste_år = alder + 1
print("Neste år er du", neste_år)
```

Kortform: `alder = int(input("Hvor gammel er du? "))`

### f-strenger – ryddig tekst-formatering

```python
navn = "Kari"
alder = 17
print(f"Hei {navn}, du er {alder} år gammel.")
```

Bruk `f"..."` og sett variabler i krølleparenteser `{}`. Mye ryddigere enn kommaer!

---

## Oppgaver

**1. Hilsen-program**  
Lag et program som spør om navn og hjemby, og skriver ut en personlig hilsen.

**2. Alder-kalkulatoren**  
Spør brukeren om fødselsåret, og regn ut (og skriv ut) omtrent hvor gammel de er. *(Tips: bruk `2025 - fødselsår`)*

**3. Handlekurv**  
Lag et program med tre varer og priser som variabler. Regn ut totalsum og skriv ut en enkel kvittering.

**4. Bonusoppgave**  
Lag et program som ber brukeren om to tall, og skriver ut summen, differansen, produktet og kvotienten av dem.

---

## Pause 🍕 (18:30–18:45)

---

## Prosjektarbeid (18:45–19:45)

Velg én (eller kombiner):
- Lag en personlig "profil-utskrift": spør om navn, alder, favorittfarge og favorittspill, og skriv ut en stilig profil
- Lag en enkel omregner (kr til euro, km til miles, celsius til fahrenheit)
- For de som vil: prøv å lage en "Mad Libs"-generator (fyll inn ord og sett dem inn i en ferdig setning)

---

## Demo og oppsummering (19:45–20:00)

**Nøkkelbegreper i dag:**
- Variabel = navngitt lagringsboks
- `input()` = hent tekst fra brukeren
- `int()` / `float()` = konverter til tall
- f-streng = ryddig tekst med variabler inne

**Neste gang:** If/else — da kan programmet ta beslutninger basert på hva brukeren sier!

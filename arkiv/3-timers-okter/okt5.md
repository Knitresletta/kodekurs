# Økt 5 – Funksjoner

## Mål for dagen
- Forstå hva en funksjon er og hvorfor vi bruker dem
- Lage egne funksjoner med `def`
- Forstå parametere og returverdier
- Se at funksjoner gjør koden kortere, ryddigere og gjenbrukbar

---

## Recap (17:00–17:20)

- Hva er forskjellen på `for` og `while`?
- Hva er FizzBuzz? (La noen forklare det til resten)
- Live-oppgave: lag en `while`-løkke som spør brukeren om tall til de skriver `stopp`

---

## Leksjon (17:20–18:30)

### Hva er en funksjon?

En funksjon er en navngitt blokk med kode du kan kalle på når du vil.  
Du har allerede brukt funksjoner: `print()`, `input()`, `int()` — de er innebygde.

Nå lager vi våre egne!

### `def` – definer en funksjon

```python
def si_hei():
    print("Hei, verden!")

si_hei()   # kaller funksjonen
si_hei()   # kaller den igjen
```

### Parametere – send inn verdier

```python
def hils(navn):
    print(f"Hei, {navn}!")

hils("Ola")
hils("Kari")
```

Flere parametere:

```python
def summer(a, b):
    print(a + b)

summer(3, 5)    # 8
summer(10, 20)  # 30
```

### `return` – send tilbake et svar

```python
def doble(tall):
    return tall * 2

resultat = doble(7)
print(resultat)   # 14
```

Uten `return` gir funksjonen tilbake `None`.  
`return` avslutter funksjonen umiddelbart.

### Standardverdier for parametere

```python
def hils(navn, hilsen="Hei"):
    print(f"{hilsen}, {navn}!")

hils("Ola")           # Hei, Ola!
hils("Kari", "God dag")  # God dag, Kari!
```

### Hvorfor funksjoner?

Uten funksjoner (gjentatt kode = rotete og vanskelig å rette):

```python
print(f"Navn: Ola  | Alder: 15 | Poeng: 42")
print(f"Navn: Kari | Alder: 17 | Poeng: 38")
print(f"Navn: Jon  | Alder: 14 | Poeng: 55")
```

Med funksjon:

```python
def vis_spiller(navn, alder, poeng):
    print(f"Navn: {navn:<6} | Alder: {alder} | Poeng: {poeng}")

vis_spiller("Ola", 15, 42)
vis_spiller("Kari", 17, 38)
vis_spiller("Jon", 14, 55)
```

Vil du endre formatet? Endre én plass, ikke tre.

---

## Oppgaver

**1. Kalkulator-funksjoner**  
Lag fire funksjoner: `legg_til(a, b)`, `trekk_fra(a, b)`, `gang(a, b)`, `del_på(a, b)`.  
Test dem alle. Håndter divisjon med null i `del_på` (hint: `if b == 0`).

**2. Er det et partall?**  
Lag en funksjon `er_partall(tall)` som returnerer `True` hvis tallet er et partall, `False` ellers.  
Test den med en `for`-løkke på tallene 1–20.

**3. Gjennomsnitt**  
Lag en funksjon `gjennomsnitt(a, b, c)` som tar tre tall og returnerer gjennomsnittet.

**4. Temperaturomregner**  
Lag to funksjoner: `celsius_til_fahrenheit(c)` og `fahrenheit_til_celsius(f)`.  
Formel: `F = C * 9/5 + 32`

**5. Bonusoppgave**  
Gjenbruk funksjoner fra oppgave 1 til å lage en interaktiv kalkulator (løkke + input + if/elif).

---

## Pause 🍕 (18:30–18:45)

---

## Prosjektarbeid (18:45–19:45)

Omstrukturere noe du har laget tidligere med funksjoner, eller bygg noe nytt:
- **Gjetteleken som funksjon**: pakk hele spillet i `def spill_gjetteleken()`
- **Quizmotor**: lag `still_spørsmål(spørsmål, riktig_svar)` som returnerer `True/False`, og bruk den for 5 spørsmål
- **Tekstbasert eventyr**: `def gå_til(sted)` som viser en beskrivelse, med `if/else` for å velge vei

---

## Demo og oppsummering (19:45–20:00)

**Nøkkelbegreper:**
- `def navn():` — definerer funksjonen
- Parametere — verdier inn
- `return` — verdi ut
- Funksjoner gjør koden **gjenbrukbar**, **testbar**, og **lesbar**

**Neste gang:** Lister og ordbøker — Python sine kraftigste måter å lagre mange ting på!

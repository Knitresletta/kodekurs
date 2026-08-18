# Økt 8 – Miniprosjekt del 2 + Demo

## Mål for dagen
- Fullføre miniprosjektet
- Presentere det man har laget for gruppen
- Feire det man har oppnådd — og se hva som er mulig videre

---

## Intro (17:00–17:20)

### Siste sprint!

I dag er siste mulighet til å ferdigstille prosjektet før demo.  
Demo er ikke en eksamen — det er en feiring.

**Hva er en god demo?**
- Vis hva programmet gjør (kjør det, ikke bare forklar)
- Si noe om hva som var vanskelig
- Si noe om hva du er stolt av
- Du trenger ikke å ha alt — vis det du har!

**Forbered presentasjonen (2–3 min per person):**
1. Hva er prosjektet ditt og hva gjør det?
2. Live demo — kjør programmet
3. Vis noe av koden du er fornøyd med
4. Hva ville du lagt til hvis du hadde mer tid?

---

## Siste koding (17:20–18:30)

Fokus: få prosjektet til å fungere for demo.

**Prioriteringsliste:**
1. Kjernefeature fungerer uten å krasje
2. Input-validering (hva skjer hvis brukeren skriver noe rart?)
3. Ryddig output — er meldingene forståelige for en som ikke kjenner koden?
4. Bonusfunksjoner — bare hvis du har tid

**Input-validering — enkel versjon:**

```python
# Sjekk at brukeren skriver et tall
svar = input("Skriv et tall: ")
if svar.isdigit():
    tall = int(svar)
    print("Du valgte:", tall)
else:
    print("Det var ikke et tall!")
```

**Fang feil med try/except:**

```python
try:
    tall = int(input("Skriv et tall: "))
    print("Du valgte:", tall)
except ValueError:
    print("Det var ikke et tall, prøv igjen.")
```

---

## Pause 🍕 (18:30–18:45)

---

## Demo-runde (18:45–19:45)

Alle presenter i tur og orden.  
Tilskuere: vær nysgjerrige og støttende — still spørsmål!

**Forslag til spørsmål fra publikum:**
- Hva var vanskeligst å få til?
- Hva ville du endret hvis du startet på nytt?
- Hva var mest gøy å kode?

---

## Avslutning og veien videre (19:45–20:00)

### Dere har lært:
- `print()` og `input()`
- Variabler og datatyper
- `if / elif / else`
- `for` og `while`-løkker
- Funksjoner med parametere og `return`
- Lister og ordbøker
- Å bygge et helt program fra bunnen av

Det er **grunnlaget** for nesten all programmering.

---

### Hva kan du gjøre videre?

**Fortsett å bygge:**
- Legg til flere features i prosjektet ditt
- Prøv å lagre data til en fil med `open()` og `json`

**Neste steg i Python:**
- `import` og moduler (f.eks. `random`, `datetime`, `os`)
- Filer: lese og skrive tekst og JSON
- Klasser og objekter (OOP)
- Nettverkstilgang og API-er

**Lær mer:**
- [boot.dev](https://boot.dev) — strukturert backend-læring (noe koster penger)
- [cs50.harvard.edu/python](https://cs50.harvard.edu/python/) — gratis kurs fra Harvard
- [replit.com](https://replit.com) — bygg og del prosjekter i nettleseren
- [automatetheboringstuff.com](https://automatetheboringstuff.com/) — gratis bok om praktisk Python

**Kom tilbake!**  
Neste kursrunde starter [DATO]. Fortell venner om det!

---

## Sertifikat

*(Valgfritt: del ut et enkelt kursbevis/sertifikat til alle som fullførte)*

```
─────────────────────────────────────────
  KODE-KURS – space4u
  Deltakersertifikat

  [Navn] har fullført 8 uker med Python
  og presentert sitt eget miniprosjekt.

  Haugvegen 72, Råholt · [Dato]
─────────────────────────────────────────
```

---

**Takk for at dere var med — og lykke til videre! 🚀**

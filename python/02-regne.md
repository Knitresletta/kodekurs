# Segment 2 · Regne

**Før dette:** [segment 1](01-forste-program.md)

---

## Ideen

Python er en kalkulator som aldri regner feil og aldri blir lei. Du kan gi den så
store tall du vil, og du kan be den regne ut ting som ville tatt deg en time.

Det som er nytt her: tall skal **ikke** ha anførselstegn rundt seg.

---

## Prøv selv

```python
print(10 + 5)
print(100 - 37)
print(6 * 7)
print(20 / 4)
```

Legg merke til at det ikke står `" "` rundt regnestykkene. Prøv forskjellen:

```python
print(2 + 2)      # 4
print("2 + 2")    # 2 + 2
```

Uten anførselstegn regner Python ut svaret. Med anførselstegn er det bare tekst,
og Python skriver det ut sånn som det står.

Alt etter `#` er en **kommentar**. Python hopper over den. Den er til deg.

### Regnetegnene

| Tegn | Betyr | Eksempel | Svar |
|---|---|---|---|
| `+` | pluss | `7 + 3` | `10` |
| `-` | minus | `7 - 3` | `4` |
| `*` | gange | `7 * 3` | `21` |
| `/` | dele | `7 / 2` | `3.5` |
| `//` | dele og kutt desimalene | `7 // 2` | `3` |
| `%` | **resten** etter deling | `7 % 2` | `1` |
| `**` | opphøyd i | `7 ** 2` | `49` |

De to rare er `//` og `%`. Tenk på 7 sjokolader delt på 2 personer: `7 // 2` er
hvor mange hver får (3), og `7 % 2` er hvor mange som blir til overs (1).

`%` kommer til å bli overraskende nyttig senere. Merk deg den.

### Skrive tekst og tall sammen

Sett komma mellom. Python setter inn et mellomrom for deg:

```python
print("3 pluss 4 er", 3 + 4)
```

---

## Oppgaver

### 🟢 Lett

1. Skriv ut hvor mange minutter det er i ett døgn. Ikke regn det ut selv — la
   Python gjøre det.
2. Skriv ut hvor mange sekunder det er i én uke.
3. Du kjøper 3 brus til 25 kr. Skriv ut totalen, med tekst foran: `Totalt: 75 kr`

### 🔵 Vanlig

4. Skriv ut hvor mange dager du har levd. (Alder × 365 holder.)
5. Du og 3 venner deler en pizza med 10 stykker. Bruk `//` og `%` til å skrive ut
   hvor mange hver får, og hvor mange som blir til overs.
6. Regn ut hvor mye 2 opphøyd i 10 blir. Og 2 opphøyd i 64. Blir tallet for stort
   for Python?

### 🟣 Strekk

7. En Roblox-konto har 1 250 Robux. En hatt koster 80. Skriv ut hvor mange hatter
   du får kjøpt, og hvor mange Robux du sitter igjen med.
8. Lag en programlinje som sjekker om 91 er et partall — altså regner ut resten når
   du deler på 2. Hva blir svaret? Prøv med 92.
9. Regn om 20 °C til fahrenheit. Formelen er `F = C * 9/5 + 32`. Skriv ut svaret
   med tekst rundt, så det står `20 grader celsius er 68.0 i fahrenheit`.

---

## Sjekkliste

- [ ] Jeg vet hvorfor `print(2 + 2)` og `print("2 + 2")` gir forskjellig svar
- [ ] Jeg kan bruke `+ - * /`
- [ ] Jeg vet hva `%` gjør
- [ ] Jeg kan skrive ut tekst og et regnestykke i samme linje

Alt huket av? **Da tar du [segment 3](03-variabler.md).**

---

### For instruktøren

Målet er skillet mellom tekst og tall. Alt annet her er øving.

- **`print("2 + 2")` mot `print(2 + 2)`** er den ene tingen som må sitte. Får du
  bare tid til å sjekke én ting hos hver, sjekk den.
- **`/` gir alltid desimaltall** i Python 3. `20 / 4` blir `5.0`, ikke `5`. Det
  irriterer noen — si at det er normalt, og at `//` finnes.
- **`%` er abstrakt for de yngste.** Bruk sjokolade eller pizza, og la dem regne
  det ut for hånd én gang først.
- **Oppgave 6** gir et absurd langt tall. Det er poenget — Python har ingen
  øvre grense for heltall, i motsetning til de fleste andre språk. Vis det frem.

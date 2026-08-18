# Segment 3 · Variabler

**Før dette:** [segment 2](02-regne.md)

---

## Ideen

En variabel er en boks du legger noe i, og som du gir et navn. Etterpå kan du
bruke navnet i stedet for det som ligger inni.

Hvorfor er det nyttig? Fordi du da kan endre verdien ett sted, og hele programmet
følger etter.

---

## Prøv selv

```python
navn = "Mia"
alder = 12

print(navn)
print(alder)
```

Likhetstegnet betyr **«legg dette inn i boksen»**. Boksen `navn` inneholder nå
`"Mia"`.

Du kan bruke variabler i regnestykker:

```python
pris = 25
antall = 3
totalt = pris * antall

print("Totalt:", totalt, "kr")
```

Endrer du `antall` til 7 og kjører på nytt, regner programmet ut alt på nytt for
deg. Det er hele poenget.

### Fire typer verdier

| Type | Ser slik ut | Heter |
|---|---|---|
| Tekst | `"Råholt"` | `str` |
| Heltall | `12` | `int` |
| Desimaltall | `3.5` | `float` |
| Sant eller usant | `True` / `False` | `bool` |

Tekst skal ha anførselstegn. Tall skal ikke.

### Variabler kan endres

```python
poeng = 0
print(poeng)     # 0

poeng = poeng + 10
print(poeng)     # 10
```

Den midterste linja ser rar ut i matematikk, men les den fra høyre: «regn ut
`poeng + 10`, og legg svaret tilbake i `poeng`.»

Kortformen er `poeng += 10`. Den kommer du til å bruke mye.

### Navn på variabler

```python
antall_liv = 3        # bra
al = 3                # dårlig — hva betyr al?
antall liv = 3        # feil — mellomrom er ikke lov
3liv = 3              # feil — kan ikke starte med tall
```

Bruk navn du forstår om en uke. `poengsum` er alltid bedre enn `p`.

### Sette tekst sammen med f-streng

```python
navn = "Mia"
alder = 12

print(f"Hei {navn}, du er {alder} år.")
```

Sett en `f` foran anførselstegnet, og putt variabler i krøllparenteser `{}`.
Mye ryddigere enn å bruke komma overalt.

---

## Oppgaver

### 🟢 Lett

1. Lag variablene `navn`, `alder` og `favorittspill`. Skriv ut alle tre.
2. Skriv om oppgave 1 til å bruke én f-streng i stedet for tre `print`.
3. Lag en variabel `poeng = 0`. Legg til 5 poeng tre ganger, og skriv ut summen.

### 🔵 Vanlig

4. Lag en kvittering: tre varer med hver sin pris og hvert sitt antall. Regn ut
   totalen og skriv ut en pen kvittering.
5. Bytt om innholdet i to variabler. `a = 1` og `b = 2` skal bli `a = 2` og
   `b = 1`. (Hint: du trenger kanskje en boks til.)
6. Lag et program med en variabel `pris = 100` og en `rabatt = 20`. Skriv ut hva
   varen koster etter rabatten. Endre `rabatt` til 50 og kjør på nytt.

### 🟣 Strekk

7. Lag et program som regner ut hvor mye du tjener på en jobb: `timelonn`,
   `timer_per_uke` og `uker`. Skriv ut summen for uke, måned og år.
8. Du har `hp = 100`. Du blir truffet av tre angrep på 12, 30 og 8. Bruk `-=` til
   å trekke fra, og skriv ut HP-en underveis etter hvert angrep.
9. Lag en variabel som inneholder `True`. Prøv `print(not True)` og
   `print(5 > 3)`. Hva slags verdi kommer ut?

---

## Sjekkliste

- [ ] Jeg vet hva `=` gjør i Python
- [ ] Jeg kan lage en variabel og bruke den i et regnestykke
- [ ] Jeg vet forskjellen på `12` og `"12"`
- [ ] Jeg kan skrive en f-streng med en variabel inni
- [ ] Jeg gir variablene mine navn som betyr noe

Alt huket av? **Da tar du [segment 4](04-input.md).**

---

### For instruktøren

- **`poeng = poeng + 10`** stopper mange. Matematikkhjernen protesterer. Les linja
  høyt fra høyre mot venstre sammen med dem: «hva er poeng pluss ti? Legg det
  svaret i poeng.»
- **`=` mot `==`** dukker først opp i segment 6, men si det gjerne nå hvis noen
  spør: ett likhetstegn legger inn, to spør.
- **f-strenger** er nye for de fleste voksne også. Vis begge måter (komma og
  f-streng), og la dem velge — de fleste går over til f-strenger av seg selv.
- **Oppgave 5 (bytte om)** er den første ekte tenkeoppgaven i kurset. Ikke røp
  hjelpevariabelen. La dem sitte litt i det.

# Segment 4 · Input

**Før dette:** [segment 3](03-variabler.md)

---

## Ideen

Til nå har programmene dine gjort det samme hver gang. Nå skal de spørre den som
kjører dem om noe — og svare forskjellig ut fra hva de får.

Det er her programmer slutter å være tekst på en skjerm og begynner å bli noe
andre kan bruke.

---

## Prøv selv

```python
navn = input("Hva heter du? ")
print(f"Hei, {navn}!")
```

Kjør det. Programmet stopper og venter. Skriv navnet ditt nederst i Thonny og
trykk enter.

Det som skjedde: `input()` skrev ut spørsmålet, ventet på deg, og la det du
skrev inn i variabelen `navn`.

Legg merke til mellomrommet etter spørsmålstegnet: `"Hva heter du? "`. Uten det
klistrer svaret ditt seg inntil spørsmålet.

### Fella: input gir alltid tekst

Prøv dette, og se hva som skjer:

```python
alder = input("Hvor gammel er du? ")
print(alder + 1)
```

Feilmelding:

```
TypeError: can only concatenate str (not "int") to str
```

Python sier: «du ba meg legge et tall til en tekst, og det går ikke.» Selv om du
skrev `12`, ligger det i boksen som **teksten** `"12"`, ikke tallet `12`.

Løsningen er `int()`, som gjør tekst om til et heltall:

```python
alder = input("Hvor gammel er du? ")
alder = int(alder)

print(f"Neste år er du {alder + 1}.")
```

Eller alt på én linje, som er det du kommer til å skrive fra nå av:

```python
alder = int(input("Hvor gammel er du? "))
```

Les den innenfra og ut: `input` henter teksten, `int` gjør den om til et tall.

Skal du ha desimaltall, bruker du `float()` i stedet for `int()`.

**Huskeregel: skal du regne med svaret, må det gjennom `int()` eller `float()`.**

---

## Oppgaver

### 🟢 Lett

1. Spør om navn og hjemby. Skriv ut en hilsen som bruker begge.
2. Spør om favorittfarge og favorittdyr, og skriv ut: `Du liker blå kaniner.`
3. Spør om et tall, og skriv ut tallet ganget med 2.

### 🔵 Vanlig

4. Spør om fødselsåret, og skriv ut omtrent hvor gammel personen er.
5. Lag en omregner: spør om antall kilometer, og skriv ut hvor mange meter det er.
6. Spør om tre tall, og skriv ut summen og gjennomsnittet.
7. Lag en Mad Libs-generator: spør om et substantiv, et verb og et adjektiv, og
   sett dem inn i en ferdig, tullete setning.

### 🟣 Strekk

8. Lag en «hvor gammel er du på Mars»-kalkulator. Ett Mars-år er 1,88 jordår.
   Spør om alder, og skriv ut Mars-alderen med `float()`.
9. Spør om en tekst, og skriv den ut 5 ganger etter hverandre på samme linje.
   (Hint: du kan gange tekst med et tall.)
10. Spør om et navn, og skriv det ut med STORE bokstaver. Prøv `.upper()` bak
    variabelen: `navn.upper()`. Finn ut hva `.lower()` og `.title()` gjør.

---

## Sjekkliste

- [ ] Jeg kan spørre brukeren om noe med `input()`
- [ ] Jeg vet at `input()` alltid gir tekst
- [ ] Jeg kan gjøre teksten om til et tall med `int()`
- [ ] Jeg kan forklare hvorfor `input("Alder: ") + 1` gir feilmelding

Alt huket av? **Da er du klar for [segment 5 — første byggeøkt](README.md) 🔨.**

---

### For instruktøren

Dette er segmentet med det viktigste enkeltbegrepet i hele stigen: **`input()`
gir tekst, alltid.** Det kommer tilbake som feilkilde i alle senere segmenter.

- **La dem få `TypeError`-en med vilje.** Ikke advar først. Feilmeldingen som
  oppstår mens de ser på, sitter mye bedre enn en regel de fikk servert.
- **`int(input(...))` er den første nøstede funksjonen de ser.** To parenteser
  som skal lukkes. Skriv den ut for hånd sammen med dem første gangen.
- **`int("tolv")` krasjer**, og det gjør `int("")` også — altså hvis de bare
  trykker enter. Det er greit foreløpig. Segment 19 rydder opp i det.
- Thonny kjører input i skallet nederst. Noen leter etter et eget vindu. Vis hvor
  markøren står.

**Segment 5 er ikke skrevet ennå.** Er noen klare for byggeøkta før den ligger
her, er oppgaven muntlig: *lag en maskin som spør brukeren om noe og regner ut
noe nyttig eller tullete.* Kvittering, aldersregner, kaloriteller, «hvor mange
timer har du spilt Roblox i livet ditt». De trenger ikke mer enn den setningen.

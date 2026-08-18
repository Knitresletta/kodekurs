# Segment 1 · Første program

**Før dette:** ingenting. Dette er starten.
**Du trenger:** Thonny åpen på skjermen.

---

## Ideen

Et program er en oppskrift. Datamaskinen leser den ovenfra og ned, én linje om
gangen, og gjør nøyaktig det som står der.

Nøyaktig. Ikke omtrent. Den gjetter aldri hva du mente. Det er derfor det er så
lett å få feil — og derfor du alltid kan finne ut hvorfor.

---

## Prøv selv

Skriv denne linja i det store feltet i Thonny og trykk på den grønne
play-knappen. Den spør kanskje om et filnavn først — kall den `hei.py`.

```python
print("Hei!")
```

Nederst i vinduet står det nå `Hei!`. Det er ditt første program.

`print` betyr «skriv ut på skjermen». Alt som står inni anførselstegnene
`" "` kommer ut akkurat som du skrev det.

Prøv flere linjer. De kjøres ovenfra og ned:

```python
print("Jeg heter Mia")
print("Jeg går på kodekurs")
print("Dette er dag 1")
```

### Feil er helt vanlig

Skriv dette med vilje, og kjør:

```python
prnt("Hei!")
```

Nå kommer det rød tekst. Det betyr ikke at du har ødelagt noe. Det betyr at
Python ikke skjønte deg. Se på den siste linja:

```
NameError: name 'prnt' is not defined
```

Den sier: «jeg vet ikke hva `prnt` er». Og det stemmer — det heter `print`.

**Rød tekst er ikke kjeft. Det er den eneste hjelpen du får, og den er ganske
god.** Les alltid den siste linja først.

---

## Oppgaver

### 🟢 Lett

1. Skriv et program som skriver ut navnet ditt.
2. Utvid det: skriv ut navnet ditt, hvor gammel du er, og hva du liker å gjøre —
   på hver sin linje.

### 🔵 Vanlig

3. Lag en meny for en restaurant som ikke finnes. Fem retter, én `print` per linje.
4. Få programmet til å skrive ut dette, nøyaktig slik:

   ```
   *
   **
   ***
   ****
   ```

5. Finn ut hva som skjer hvis du skriver `print()` helt uten noe inni.

### 🟣 Strekk

6. Bruk `*`-er til å tegne en firkant som er 5 tegn bred og 5 tegn høy.
7. Prøv `print("Hei" * 10)`. Hva skjedde? Bruk det til å lage en strek som er
   40 tegn lang.
8. Skriv ut et anførselstegn på skjermen. Altså at det faktisk står `"` i svaret.
   Dette er vanskeligere enn det ser ut. Prøv deg frem.

---

## Sjekkliste

- [ ] Jeg har kjørt et program og sett svaret nederst i Thonny
- [ ] Jeg vet hva `print()` gjør
- [ ] Jeg har fått en feilmelding, lest den, og funnet ut hva som var galt
- [ ] Jeg vet at datamaskinen kjører linjene ovenfra og ned

Alt huket av? **Da tar du [segment 2](02-regne.md).**

---

### For instruktøren

Hele segmentet er egentlig ett mål: at de får noe til å kjøre og ser at det ikke
er magi. Blir det bare oppgave 1–2 den første tirsdagen, er det en god tirsdag.

- **Oppsett tar tid.** Regn med at første halvdel går til Thonny, filnavn og «hvor
  ble det av svaret mitt». Ha Thonny ferdig installert på klubbmaskinene.
- **Anførselstegn er den store snublesteinen.** Smarte anførselstegn fra Word eller
  Discord (`"` i stedet for `"`) gir en feilmelding ingen tiåring knekker. Sjekk
  det først når noe uforklarlig ikke virker.
- **Oppgave 8** har flere løsninger (`'...'` eller `\"`). La dem lete litt før du
  røper noe — de finner det, og det er en god følelse.
- Får noen det til på ti minutter: send dem videre til segment 2. Ikke hold igjen.

# Konseptkart

Hvilket segment i hvert spor som dekker hvilket konsept. To formål:

- **Bytte spor.** En som har kommet til Scratch-segment 7 og vil over på Python
  skal slippe å begynne på null — finn raden, se hvor de lander.
- **Felles åpning.** Når du skal si noe i 10-minutteren som treffer alle, sjekk
  hvilke konsepter gruppa faktisk har vært innom på tvers av sporene.

Konseptet er det samme. Måten det ser ut på er ikke.

| Konsept | Python | Scratch | Lua / Roblox |
|---|---|---|---|
| Kjøre sitt første program | 1 | 1 | 1 |
| Få noe til å bevege seg | – | 1 | 3 |
| Endre noe som allerede finnes | – | 2 | 1 |
| Flere ting samtidig | – | 2 | – |
| Regne med tall | 2 | (6) | 2 |
| Variabler | 3 | (6) | 2 |
| Ta imot noe fra brukeren | 4 | (9) | – |
| Lage noe eget 🔨 | 5 | 4 | 4 |
| Valg (hvis … så) | 6 | (7) | (6) |
| Flere valg, og/eller | 7 | (7) | (6) |
| Gjenta et bestemt antall ganger | 9 | 3 | 3 |
| Gjenta så lenge noe er sant | 10 | 3 | 3 |
| Hendelser — noe skjer når … | – | (5) | (5) |
| Tilfeldighet | 11 | – | – |
| Funksjoner / egne blokker | 13–14 | (10) | (10) |
| Lister | 15–16 | (11) | – |
| Ordbøker / navngitte verdier | 17–18 | – | – |
| Håndtere feil | 19 | – | – |

**12** = dekkes i dette segmentet.
**(12)** = planlagt i det segmentet, men ikke skrevet ennå.
**–** = ikke et eget segment i dette sporet.

Legg merke til de tre øverste radene: Python har ingenting i dem. Det er ikke en
mangel ved Python — det er at Scratch og Roblox begynner med en verden som allerede
finnes, mens Python begynner med en tom skjerm. Sporene møtes først ved «variabler».

## Ting som ikke oversetter rett

- **Scratch har ingen `input()`.** Det nærmeste er «spør … og vent», og det gir
  alltid tekst — akkurat som i Python. Det er en fin bro mellom sporene.
- **Scratch har ingen `return`.** Egne blokker kan gjøre noe, men ikke sende en
  verdi tilbake. En som kommer fra Scratch må lære `return` fra bunnen.
- **Scratch kjører flere figurer samtidig.** Det møter de allerede i segment 2, og
  det er noe Python-sporet ikke kommer i nærheten av. Den som går fra Scratch til
  Python mister noe her, og det er verdt å si.
- **Lua teller fra 1, Python teller fra 0.** Den vanligste snublesteinen ved bytte
  mellom akkurat de to. Si det høyt før de finner det ut selv.
- **Lua setter sammen tekst med `..`, ikke `+`.** Den nest vanligste. `+` er bare for
  tall, og feilmeldingen er heldigvis tydelig.
- **I Roblox skjer alt inne i en verden som allerede finnes.** Det er ingen tom
  skjerm å begynne på, og ingen `print` som er hovedpoenget. Lua-stigen begynner
  derfor i den andre enden: få noe til å bevege seg.
- **Roblox gir deg spilleren gratis.** En figur som kan gå og hoppe finnes fra første
  Play-trykk, uten en linje kode. Det er derfor Lua-sporet kan bygge en spillbar
  hinderløype allerede i segment 4, mens Python-sporet fortsatt skriver tekst.

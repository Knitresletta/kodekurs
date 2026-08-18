# Lua / Roblox-sporet

Dette sporet finnes av én grunn: mange av dem som kommer, spiller allerede Roblox
og har lyst til å lage sitt eget. Den motivasjonen er verdt å bygge på — de sitter
med et mål før de har skrevet en eneste linje.

Lua er språket Roblox bruker. Det er lite og ryddig, og ligner nok på Python til
at de to sporene forsterker hverandre.

**Passer fra rundt 12 år.** Roblox Studio er et proft verktøy med mye å se på, og
det krever litt mer tålmodighet enn Thonny.

---

## Verktøy

Vi bruker **[Roblox Studio](https://create.roblox.com/)** — gratis, og allerede
installert på klubbmaskinene.

Du logger inn med **klubbens konto**, ikke din egen. Da slipper vi at noen glemmer å
logge ut av privatkontoen sin på en delt maskin, og alle lagrer likt.

Prosjektene lagrer du som fil: **File → Save to File** gir deg en `.rbxl`-fil som du
legger i mappa med navnet ditt. Neste tirsdag åpner du den med **File → Open from
File**.

Studio er det samme verktøyet som folk som lager Roblox-spill på ordentlig bruker.
Det finnes ingen «voksenversjon» du skal over på senere — du sitter i den fra første
tirsdag.

---

## Stigen

Ta segmentene i rekkefølge. Du bestemmer farten selv.

| # | Segment | Du lærer |
|---|---|---|
| 1 | [Din første del](01-forste-del.md) | Deler, Explorer, skript, egenskaper, `Anchored` |
| 2 | [Variabler](02-variabler.md) | `local`, `..`, `Vector3`, kommentarer |
| 3 | [Få noe til å bevege seg](03-bevegelse.md) | `while true do`, `task.wait()`, `for` |
| 4 | 🔨 [**Bygg: en hinderløype**](04-bygg-hinderloype.md) | Lag noe eget av segment 1–3 |
| 5 | Hendelser | Hva skjer når noen tar på delen |
| 6 | Hvis / ellers | Valg |
| 7 | Løkker | `for` og `while` på ordentlig |
| 8 | 🔨 **Bygg: et felle-rom** | Noe som reagerer på spilleren |
| 9 | Poeng og leaderboard | Tall som følger spilleren |
| 10 | Funksjoner | Gi et navn til noe du gjør ofte |
| 11 | Flere spillere samtidig | Server og klient |
| 12 | 🔨 **Bygg: en spillbar bane** | Ditt eget, og andre spiller den |

Segment 5 og oppover skrives fortløpende.

Rekkefølgen er snudd sammenlignet med Python. I Roblox er det ingen tom skjerm å
begynne på — det er en verden som allerede finnes, og det du skriver endrer noe i
den. `print` er ikke poenget her, det er et feilsøkingsverktøy.

---

## Når du står fast

1. **Er delen `Anchored`?** Deler som ikke er forankret faller ned og forsvinner i
   det du trykker Play. Dette er den vanligste feilen i hele sporet.
2. **Ligger skriptet der du tror?** Sjekk i Explorer. `script.Parent` peker på det
   skriptet faktisk ligger inni.
3. **Les den røde teksten i Output.** Den sier hvilken linje det gjelder — dobbeltklikk
   på den, så hopper Studio dit.
4. **Bygde du mens Play kjørte?** Da er det borte. Bygg i vanlig modus, test i Play.
5. **Spør.** Det er derfor vi er her.

---

## Ting å være obs på

- **Lua teller fra 1**, Python fra 0. Den som bytter mellom sporene går i den
  fella minst én gang. Si det høyt.
- **Lua bruker `..` for å sette sammen tekst**, ikke `+`. Den andre store forskjellen
  fra Python.
- **Roblox Studio krever konto og innlogging.** Regn med at første tirsdag går til
  oppsett, akkurat som med Thonny.
- **Publisering er ikke en del av kurset.** Å lage noe er målet. Å legge det ut
  til andre er noe de gjør hjemme, og bør snakke med foreldrene om først.

---

### For instruktøren

- **Dette sporet trenger aldri et verktøybytte.** Studio *er* proffverktøyet — en som
  tjener penger på Roblox bruker nøyaktig samme app som en tolvåring på klubben. Der
  Python-sporet planlegger en utgang fra Thonny rundt segment 15, har dette sporet
  ingenting å gradere til. Si det til dem; det er motiverende å vite.
- **Vanskeligheten ligger i starten i stedet.** Bruk **klubbens startfil** — en `.rbxl`
  med ryddig baseplate der Explorer og Output allerede er åpne. Nye deltakere skal
  ikke møte et tomt Studio med tolv paneler første tirsdag.
- **Skru av Studios innebygde AI-assistent** på klubbmaskinene. Den skriver Lua for
  dem, og hele poenget med segment 1 er at de skal lese sin egen feilmelding. Roblox
  dytter den fram, så sjekk at den er av etter oppdateringer.
- **Studio bytter grensesnitt jevnlig.** Segmentene beskriver knapper så generelt som
  mulig, men kontroller dem mot skjermen før en ny deltaker settes i gang. Er noe
  flyttet, si det høyt — ellers tror de at de gjør feil.
- **`Anchored` og Play-modus-fella** er de to tingene som ødelegger en tirsdag. Begge
  står i segmentene, men de må sies høyt også.

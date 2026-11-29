# Reflektion

Här går jag igenom fyra val jag gjorde när jag byggde verktyget, de fördjupningar jag valde och vad som skulle behöva ändras i en större miljö. Projektet är skrivet på engelska, så jag använder de engelska namnen. Tabellen sist i `README.md` visar vad de heter i uppgiften.

## 1. Servrarna ligger i en lista med dictionaries

Alla servrar ligger i en lista, och varje server är en dictionary med sex nycklar, till exempel `name` och `status`. Alternativet hade varit en dictionary med serverns namn som nyckel, så att `servers['web01']` ger servern direkt.

Jag valde listan för att den har samma form som JSON-filen, så det som `load_servers` i `storage.py` läser in kan användas som det är. Programmet går dessutom oftast igenom alla servrar, och då blir nästan allt en enkel `for`-loop.

Nackdelen är att `find_server` i `menu.py` måste leta igenom hela listan för att hitta en server. Listan hindrar inte heller att två servrar får samma namn, så det kontrollerar jag själv när en server läggs till (menyval 5 i `run_menu`).

Om programmet mest slog upp enstaka servrar på namn skulle jag byta till en dictionary med namnet som nyckel. Då kan två servrar inte ha samma namn.

## 2. Programmet sparar efter varje ändring

`save_servers` anropas direkt efter varje ändring: efter en kontroll, när en server läggs till och när en tas bort (i `run_menu` i `menu.py`). Alternativet hade varit att spara en enda gång, när användaren väljer 0 och avslutar.

Om programmet bara sparade vid avslut skulle alla ändringar försvinna om användaren stänger terminalen eller trycker Ctrl+C. Nu stämmer filen alltid med det som visas på skärmen.

Priset är att hela filen skrivs om varje gång (`save_servers` i `storage.py`), även om bara ett värde har ändrats. Jag måste också komma ihåg att anropa `save_servers` i varje nytt menyval som ändrar något.

Med en mycket större fil skulle det bli långsamt att skriva om allt varje gång. Då skulle jag spara mer sällan, till exempel med ett eget menyval för att spara.

## 3. Kontrollen körs med `ping` via `subprocess`

Funktionen `ping` i `checks.py` kör kommandot `ping` med `subprocess.run` och tittar på exitkoden. Jag hade kunnat skriva kontrollen själv i Python, men `ping` finns redan och är det kommando jag ändå hade kört för hand. Kontrollen blir bara några rader kod, och med `--verbose` visas kommandot så att jag kan köra det själv i terminalen.

Kommandot skickas som en lista där adressen är ett eget element, i stället för som en enda sträng. Det valde jag för att adressen skrivs in av användaren. I en lista är adressen alltid ett enda argument till `ping`, så det användaren skriver kan aldrig köras som ett eget kommando.

Det finns två nackdelar. Flaggorna `-c` och `-W` fungerar på Linux och WSL men inte på samma sätt på Windows. Status `up` betyder dessutom bara att maskinen svarar, så `db01` kan vara `up` fast databasen inte fungerar.

Skulle verktyget köras på Windows också behöver kommandot andra flaggor där. Vill jag veta att själva tjänsten fungerar räcker inte `ping`. Då måste kontrollen prata med tjänsten, till exempel databasen.

## 4. Både textmeny och CLI-läge

Utan flaggor startar en meny (`run_menu` i `menu.py`). Med en flagga som `--list` eller `--check-all` gör programmet en sak och avslutas (`main()` i `main.py`). Jag hade kunnat ha bara det ena.

Menyn är enklast för den som inte kan flaggorna. Flaggorna behövs för skript, som inte kan svara på frågor. Båda lägena använder samma funktioner: både menyval 3 och `--check-all` anropar `check_all_servers`, så logiken finns på ett ställe.

Nackdelen är att det blir två lägen att testa. De kan inte heller göra exakt samma saker, eftersom det bara går att lägga till och ta bort servrar i menyn.

Om verktyget bara kördes automatiskt skulle jag ta bort menyn, eftersom ingen skulle använda den.

## Fördjupningarna jag valde

Jag gjorde tre av fördjupningarna: säkrare inmatning, rapport med sammanfattning och `--verbose`.

Säkrare inmatning valde jag för att felaktiga värden annars sparas i JSON-filen och ställer till det senare. Ett namn med mellanslag blir till exempel krångligt att använda med `--check`. `ask` i `menu.py` frågar igen tills svaret inte är tomt, och `ask_name` bygger på `ask` och godkänner inte heller mellanslag.

CSV-filen har en rad per server, så den som vill veta hur många som är nere måste räkna själv. Därför lade jag till sammanfattningen. `export_summary` i `storage.py` skriver antalet `up`, `down` och `unknown`, totalt och per miljö. Själva räkningen görs i `count_statuses`, som används för varje grupp.

`--verbose` är till för felsökning. När en server blir `down` vill jag se exakt vilket kommando som kördes, och eftersom datafilen kan styras med en miljövariabel vill jag också se vilken fil programmet faktiskt läste. Utan flaggan är utskriften kort, och det passar skript.

## Om verktyget användes i en större miljö

### 1 000 servrar

Det största problemet är tiden. `check_all_servers` i `checks.py` pingar en server i taget, och varje ping väntar upp till två sekunder på svar. Om alla servrar är nere tar det över en halvtimme. Programmet skulle behöva kontrollera flera servrar samtidigt, och det har jag inte lärt mig än.

Tabellen från `print_servers` skulle också bli för lång att läsa. Då vill man bara se de servrar som är `down`.

Att `find_server` letar igenom hela listan är däremot inget problem. Jämfört med en enda ping går det fort även med 1 000 servrar.

### Automatiskt varje natt i en pipeline

`--check-all` fungerar redan utan inmatning och ger exitkod 1 om någon server är nere. Men några saker skulle behöva ändras:

- Exitkoden säger för lite. 1 betyder både att en server är nere och att namnet inte finns (`--check` i `main()`).
- Det finns ingen historik. `servers.json` visar bara den senaste kontrollen, så nästa natts körning skriver över den förra. Utskriften syns bara på skärmen, och på natten är det ingen som tittar. Fördjupningen "historik" i uppgiften hade löst det.
- Om jobbet också kör `--export` sparas rapporterna där programmet körs ifrån (`report_path` i `storage.py`), och de tas aldrig bort. Två filer per natt blir över 700 på ett år.
- Startas programmet utan flagga öppnas menyn, och den kräver att någon skriver in ett val. I en pipeline finns ingen som gör det, så jobbet fastnar eller kraschar.

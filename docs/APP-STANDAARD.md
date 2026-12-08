# Standaard voor elke app van GrAIttstudio

Vastgesteld door Paul, 8 december 2026. Elke nieuwe app krijgt dit vanaf het begin, zonder erom te vragen;
bestaande apps nemen het mee zodra eraan gewerkt wordt. Meld bij oplevering wat er in zit en wat niet.

## 1. Menu en uiterlijk
- [ ] **De Knik** als menuknop: vlagkleuren, zwaaiend handje (1x per dag), 220 ms, toetsenbord en verminderde beweging. Voorbeeld: travelcaregoapp/src/components/Knik.tsx
- [ ] **Taalknop** in het menu (nl, en, de, fr, es); nieuwe teksten meteen in alle talen
- [ ] **Beeld**: donker, licht en automatisch
- [ ] **Update**: rood bolletje bij een nieuwe versie (in een winkelversie verwijst het naar de winkel of staat het uit)
- [ ] **Delen met vrienden**: WhatsApp en link
- [ ] **Logo**, klikbaar naar https://graittstudio.com
- [ ] Elk scherm past op telefoon (375 px) en computer: `100dvh`, veilige randen, niets belangrijks afsnijden

## 2. Over deze app en juridisch
- [ ] **Over deze app**: GrAIttstudio (vof), Bankastraat 2G, 8022 PV Zwolle, KvK 42240606, hallo@graittstudio.com
- [ ] Versienummer, "vraag stellen of fout melden" en de open-source-onderdelen met licentie. Voorbeeld: travelcaregoapp/src/instellingen/OverDezeApp.tsx
- [ ] Link naar **privacybeleid** en **gebruiksvoorwaarden** (ook als openbare webpagina)
- [ ] **Akkoord** bij registratie of eerste start
- [ ] Voorwaarden: hulpmiddel, richtlijnen, eigen risico, aansprakelijkheid voor zover de wet toestaat
- [ ] Bij AI: duidelijk zeggen dat het AI is en dat het fout kan zijn
- [ ] Bij verkoop: prijs, opzeggen en 14 dagen bedenktijd
- [ ] Nieuwe dienst die persoonsgegevens krijgt: verwerkingsregister en privacytekst bijwerken

## 3. Winkeleisen (Google Play en Apple)
Volledige Play-lijst: `docs/PLAY-STORE.md`. Regels veranderen jaarlijks: bij indienen opnieuw controleren.
- [ ] Doel-API 36, 16 KB-paginagrootte, rand-tot-rand
- [ ] Account verwijderen in de app én via een webadres (als er accounts zijn)
- [ ] Eigen uitleg vóór locatie, camera, microfoon, contacten of meldingen
- [ ] Melden en blokkeren bij inhoud die anderen zien
- [ ] Systeem-fotokiezer; locatie alleen op de voorgrond; nooit heimelijk volgen
- [ ] Digitale aankopen via Play Billing / StoreKit; geen eigen updater in de winkelversie
- [ ] Testaccount voor de keurder
- [ ] iPhone: Sign in with Apple naast andere externe inlog, doelteksten per toestemming, privacy-manifest en -labels, trackingvraag bij volgen, leeftijdsclassificatie

## 4. Werkwijze
- [ ] Privérepo onder graittstudio, werken op **OT-Dev** (bestaande repo's met FE-Dev: Menno hernoemt)
- [ ] Eerst een ticket (verhaal, DoR, acceptatiecriteria, DoD); Menno kan alles zien (label `voor-po`)
- [ ] Nooit kentekens, nooit echte gegevens in schermafbeeldingen
- [ ] Pagina op de site volgens het vaste sjabloon bijwerken; uploaden gebundeld en na Pauls akkoord
- [ ] Herbruikbare onderdelen als voorstel (PR) naar graitt-ui
- [ ] Ondertekensleutel bewaren op de BitLocker-sticks
- [ ] Naam altijd als **GrAIttstudio**

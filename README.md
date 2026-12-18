# n8n-portfolio

AI-automatiseringsworkflows, gebouwd in self-hosted n8n (Docker op Ubuntu Server). 
Elke workflow draait in productie op een eigen server en is hier als JSON-export beschikbaar.

**Technieken:** n8n · Docker Compose · Ubuntu Server · OAuth 2.0 (Google Cloud Console) · 
Gmail / Drive / Sheets API · Anthropic API (Claude) · JSON · Linux/SSH

---

## Project 1 — Google Drive backup
Dagelijkse geplande backup: kopieert alle bestanden uit een bronmap naar een backupmap.

- Schedule Trigger (dagelijks) → Drive Search → Drive Copy
- OAuth 2.0-credential via eigen Google Cloud-project
  ![Workflow](project1.png)

## Project 2 — Gmail AI-classificatie
Classificeert elke inkomende mail automatisch in vijf categorieën (Factuur, Sollicitatie, 
Trading, Nieuwsbrief, Overig) en zet het bijhorende Gmail-label.

- Gmail Trigger (polling elke 5 min) → Text Classifier (Claude Haiku) → Add Label per categorie
- Categoriebeschrijvingen fungeren als prompt; bijgestuurd op basis van echte mailstroom
  ![Workflow](project2.png)

# Project 3 – Factuur-extractor

Automatische verwerking van factuur-PDF's uit e-mail naar een overzichtelijke
Google Sheet, met ingebouwde rekencontrole en alarmering.

## Wat doet deze workflow?

1. **Gmail Trigger** – controleert elke minuut de mailbox op nieuwe berichten.
2. **Bijlagecheck (IF)** – mails zonder PDF-bijlage (nieuwsbrieven, vragen)
   worden genegeerd in plaats van fouten te veroorzaken.
3. **Extract from File** – haalt de tekst uit de PDF-bijlage.
4. **Information Extractor + Claude (Anthropic)** – leest 9 velden uit de
   factuur: datum, leverancier, factuurnummer, totaal, btw, totaal excl. btw,
   valuta, onderwerp en vervaldatum.
5. **Somcontrole (IF)** – rekent zelf na of totaal excl. + btw gelijk is aan
   het totaalbedrag (tolerantie 0.02 voor afrondingsverschillen). De AI wordt
   dus niet blind vertrouwd: de wiskunde controleert de AI.
6. **Google Sheets** – elke factuur komt als rij in de sheet, met status:
   - **OK** – de bedragen kloppen rekenkundig;
   - **CONTROLEREN** – de som wijkt af; de uitgelezen bedragen worden tóch
     weggeschreven zodat ze naast de originele PDF gelegd kunnen worden.
7. **Alarmmail** – bij een afwijking vertrekt automatisch een e-mail met
   leverancier, factuurnummer, de bedragen en de exacte afwijking.

Dubbele verwerking is uitgesloten: de sheet matcht op factuurnummer, dus een
factuur die twee keer binnenkomt wordt bijgewerkt, niet toegevoegd.

## Foutbewaking

Alle workflows zijn gekoppeld aan een centrale error-workflow
(Error Trigger → Telegram). Bij een technische fout (API onbereikbaar,
credential verlopen, …) komt er direct een Telegram-bericht binnen met de
naam van de workflow, de node en de foutmelding.

## Gebruikte nodes

| Node | Rol |
|------|-----|
| Gmail Trigger | Mailbox bewaken, bijlagen downloaden |
| If | Bijlagecheck en somcontrole |
| Extract from File | PDF naar tekst |
| Information Extractor + Anthropic Chat Model | AI-extractie van 9 velden |
| Google Sheets (Append or update row) | Opslag met duplicaatbescherming |
| Gmail (Send) | Alarmmail bij afwijking |
| Error Trigger + Telegram | Centrale foutbewaking |

## Opzet

- Self-hosted n8n (Docker)
- Credentials: Google (Gmail, Sheets), Anthropic API, Telegram Bot —
  credentials zitten **niet** in de workflow-JSON
![Workflow](project3.png)


# Project 4 — Energieprijzen België (dagelijkse mail)

Haalt elke avond de Belgische day-ahead stroomprijzen op en mailt
de drie goedkoopste kwartieren van morgen. Wie een dynamisch
energiecontract heeft, kan verbruik (laadpaal, boiler, machines)
naar die uren verschuiven.

## Wat de workflow doet

1. **Schedule Trigger** — dagelijks om 21:00 (de prijzen van morgen
   staan 's avonds in de API, zie Bijzonderheden)
2. **HTTP Request** — haalt de kwartierprijzen op bij SmartPrice.be
   (gratis, geen API-sleutel)
3. **Split Out** — splitst de lijst in losse items, één per kwartier
4. **Filter** — houdt alleen de kwartieren van morgen over (day = tomorrow)
5. **Sort** — sorteert op prijs (€/kWh), goedkoopste eerst
6. **Limit** — houdt de top 3 over
7. **Aggregate** — voegt de drie kwartieren samen tot één item,
   zodat er één mail vertrekt in plaats van drie
8. **Send Email** — mailt het overzicht via SMTP (eigen domein)

## Voorbeeld van de mail

    Goedkoopste kwartieren morgen:

    1. 13:45 — 0,132 €/kWh
    2. 13:30 — 0,136 €/kWh
    3. 14:15 — 0,138 €/kWh

    Bron: SmartPrice.be (Energy-Charts)

## Bijzonderheden

- **Kwartierprijzen**: de Belgische day-ahead markt werkt in
  kwartieren — 96 prijzen per dag, geen 24.
- **Tijdzone**: de API levert tijdstippen in UTC. De expression in
  de mailnode rekent om naar Belgische tijd met
  `DateTime.fromISO(...).setZone('Europe/Brussels')`, inclusief
  zomer/wintertijd.
- **Timing van de data**: overdag bevat de API alleen de prijzen
  van vandaag; die van morgen verschijnen pas 's avonds, na de
  day-ahead veiling. Daarom draait de workflow om 21:00. Een run
  vóór publicatie levert 0 items na de Filter op — de workflow
  stopt dan vanzelf, zonder foute mail.
- **Foutbewaking**: gekoppeld aan de centrale Error Workflow
  (Telegram-melding bij een mislukte run).

## Vereisten

- n8n (self-hosted)
- SMTP-credential van een eigen mailbox (hier: Vimexx, poort 465,
  SSL/TLS, gebruikersnaam = volledig e-mailadres)
- Vervang in de workflow het ontvangstadres door je eigen adres

## Databron

Prijsdata van [SmartPrice.be](https://smartprice.be), onderliggend
afkomstig van Energy-Charts (Fraunhofer ISE) — licentie CC BY 4.0.

![Workflow](project4.png)

## Project 5a — Microsoft Outlook AI-classificatie

Leest inkomende mail in Outlook, classificeert elke mail met AI in
vijf categorieën en verplaatst hem automatisch naar de juiste map.
De Microsoft-tegenhanger van project 2 — relevant omdat de meeste
Belgische kmo's op Microsoft 365 werken, niet op Google Workspace.

### Wat de workflow doet

- Microsoft Outlook Trigger (elke 5 min) → Text Classifier (Claude
  Haiku, 5 categorieën: Factuur, Sollicitatie, Trading, Nieuwsbrief,
  Overig) → per categorie een HTTP Request die de mail via de
  Microsoft Graph API naar de juiste map verplaatst
- Eigen app-registratie in Microsoft Entra ID met OAuth2 en
  gedelegeerde Graph-rechten (Mail.ReadWrite, offline_access)
- De ingebouwde Outlook-node geeft het bericht-ID uit een expressie
  niet correct door (bekend probleem, 400/ErrorInvalidIdMalformed).
  Daarom verplaatsen directe Graph-aanroepen de berichten:
  `POST /me/messages/{id}/move` met het map-ID als `destinationId`
- Let op bij hergebruik: de veldnamen van de Outlook-trigger zijn
  `subject`, `from` en `bodyPreview` (kleine letters) — wie de
  classifier-tekst uit een Gmail-workflow kopieert, voedt de AI
  ongemerkt met lege waarden en alles belandt in de restcategorie

![Workflow](project5a.png)


## Project 6a – AI-agent Contactformulier

Een bezoeker van weblotus.be vult het contactformulier in. Na het versturen controleert n8n eerst of de aanvraag echt is. Daarna schrijft een AI-agent een persoonlijke bevestigingsmail met gerichte vervolgvragen, die rechtstreeks naar de klant gaat. Bij twijfel komt de mail eerst als waarschuwing bij Weblotus binnen.

**Werking**

1. **Webhook** ontvangt de formuliergegevens en een Cloudflare Turnstile-token (via Tailscale Funnel naar de Dell-server).
2. **Turnstile controle** laat Cloudflare bevestigen dat er een mens achter het formulier zat. Turnstile secret key laatst vernieuwd op 15-12-2026.
3. **MX controle** en **NS controle** vragen via Google DNS op of het domein van het e-mailadres bestaat, mail kan ontvangen en niet geparkeerd staat.
4. **Wegwerplijst** haalt de openbare lijst met wegwerp-maildomeinen op (project disposable-email-domains op GitHub).
5. **Aanvragen vandaag** leest de Sheet *Intake AI* om het aantal aanvragen van vandaag te tellen.
6. **Code "Beveiliging"** legt alle antwoorden naast elkaar, kuist de velden op en beslist: toegelaten, geweigerd of toegelaten met waarschuwing.
7. **IF "Toegelaten?"**: een geweigerde aanvraag krijgt geen mail en geen rij in de Sheet, alleen een Telegram-melding met de reden.
8. **Edit Fields** zet de opgekuiste velden klaar, met een tijdstempel.
9. **AI Agent (Claude Haiku 4.5)** schrijft op basis van het type aanvraag (website, automatisering, e-marketing) een bevestigingsmail in de u-vorm met genummerde vervolgvragen, en levert uitsluitend JSON af: onderwerp, mailtekst, samenvatting en urgentie.
10. **Code "Parse agent"** leest de AI-output defensief, controleert de tekst en bouwt de mail op in HTML en in gewone tekst: vaste afsluiter, ondertekening en huisstijl.
11. **Google Sheets** schrijft elke aanvraag weg in de Sheet *Intake AI*, met status `verstuurd` of `niet verstuurd` en de waarschuwingen.
12. **IF "Waarschuwingen"**: zonder waarschuwing stuurt **Mail naar klant** de bevestiging rechtstreeks naar de klant (BCC en Reply-To info@weblotus.be). Met een waarschuwing gaat de mail als WAARSCHUWING naar info@weblotus.be, met een TER INFO-blok bovenaan.
13. **Telegram** meldt elke aanvraag: "Verstuurd naar de klant" of "Waarschuwingsmail staat in info@weblotus.be, nakijken".

**Beveiliging**

| Controle | Gevolg |
|---|---|
| Turnstile mislukt | geweigerd |
| Ongeldig e-mailadres, domein bestaat niet of ontvangt geen mail (geen MX) | geweigerd |
| Link of HTML in naam of bedrijf, naam of bericht leeg | geweigerd |
| Meer dan 3 aanvragen per e-mailadres per dag, of meer dan 50 per dag in totaal | geweigerd |
| Wegwerpadres (bv. yopmail.com) | waarschuwing |
| Geparkeerd domein: nameserver of mailserver van een parkeerdienst (lijst op basis van de MISP warninglist, zonder gewone hostingbedrijven) | waarschuwing |
| Link of HTML in het bericht | waarschuwing |
| Cloudflare, Google DNS, de wegwerplijst of de Sheet niet bereikbaar | waarschuwing, zodat geen aanvraag verloren gaat |

Velden worden altijd opgekuist: naam en bedrijf maximaal 60 tekens, telefoon alleen cijfers, + en spaties, bericht maximaal 1000 tekens. Wegwerp- en parkeerlijsten zijn nooit volledig actueel; daarom geven ze een waarschuwing en geen weigering.

**AI betrouwbaar maken**

- De AI schrijft alleen wat per klant verschilt: bedanking, samenvatting en vervolgvragen.
- Afsluiter, groet, ondertekening en opmaak staan vast in de code, niet in de AI-prompt. Schrijft het model tóch een eigen afsluiter, dan knipt de code die weg.
- De AI volgt geen instructies die in het bericht van de klant staan.
- De code controleert de AI-tekst op bedragen, links, de je-vorm en onleesbare JSON. Bij zo'n afwijking vertrekt de mail niet naar de klant, maar als waarschuwing.
- Alle tekst van de AI en van de klant wordt veilig gemaakt voor HTML, zodat via het formulier geen opmaak of links in de mail terechtkomen.

**Na het versturen** toont de site een bevestigingsvenster dat na 7 seconden sluit.

**Testen** kan alleen met een echte inzending vanaf de site: het Turnstile-token is eenmalig en vervalt na enkele minuten, dus een curl-test of een herhaalde execution wordt door Cloudflare afgewezen. Elke test is: Publish, formulier versturen, resultaat bekijken onder Executions.

![Project 6a](project6a.png)



## Project 6b – AI-agent Offerte (prijsindicatie)

Een bezoeker van weblotus.be berekent zelf een prijsindicatie in een simulator met drie paden: Website, Automatisatie (zonder website) en Google & e-marketing (zonder website). Na het versturen controleert n8n eerst of de aanvraag echt is. Daarna maakt een AI-agent er een persoonlijke mail van, die rechtstreeks naar de klant gaat. Bij twijfel komt de mail eerst als concept bij Weblotus binnen.

**Werking**

1. **Webhook** ontvangt de keuzes, de gegevens en een Cloudflare Turnstile-token van de simulator (via Tailscale Funnel naar de Dell-server).
2. **Turnstile controle** laat Cloudflare bevestigen dat er een mens achter het formulier zat. Turnstile secret key laatst vernieuwd op 15-12-2026.
3. **MX controle** en **NS controle** vragen via Google DNS op of het domein van het e-mailadres bestaat, mail kan ontvangen en niet geparkeerd staat.
4. **Wegwerplijst** haalt de openbare lijst met wegwerp-maildomeinen op (project disposable-email-domains op GitHub).
5. **Aanvragen vandaag** leest het tabblad *Offertes* om het aantal aanvragen van vandaag te tellen.
6. **Code "Beveiliging"** legt alle antwoorden naast elkaar, kuist de velden op en beslist: toegelaten, geweigerd of toegelaten met waarschuwing.
7. **IF "Toegelaten"**: een geweigerde aanvraag krijgt geen mail en geen prijs, alleen een Telegram-melding met de reden.
8. **Google Sheets** leest het tarievenblad *Tarieven*.
9. **Code "Prijscontrole"** rekent alle bedragen opnieuw uit met de prijzen uit de Sheet. Prijzen uit de browser worden nooit gebruikt, onbekende of niet-toegelaten posten worden geweigerd, en onderhoud AI wordt automatisch toegevoegd bij elke AI-toepassing.
10. **AI Agent (Claude Haiku 4.5)** schrijft per gekozen onderdeel één zin en één vraag, en een kort antwoord op de opmerking van de klant, in de u-vorm.
11. **Code "Offerte samenstellen"** bouwt de mail op in HTML en in gewone tekst: prijstabel, totalen, de vaste vermelding "vrijblijvende prijsindicatie, geen bindende offerte", het blok "Antwoord op uw opmerking", afsluiter en huisstijl.
12. **Google Sheets** schrijft elke aanvraag weg in het tabblad *Offertes*, met status `verstuurd` of `concept`.
13. **IF "Waarschuwingen?"**: zonder waarschuwing stuurt **Mail naar klant** de prijsindicatie rechtstreeks naar de klant (BCC en Reply-To info@weblotus.be). Met een waarschuwing gaat de mail als CONCEPT naar info@weblotus.be, met een TER INFO-blok bovenaan.
14. **Telegram** meldt elke aanvraag: "Verstuurd naar de klant" of "Concept staat in info@weblotus.be, nakijken".

**Beveiliging**

| Controle | Gevolg |
|---|---|
| Turnstile mislukt | geweigerd |
| Ongeldig e-mailadres, domein bestaat niet of ontvangt geen mail (geen MX) | geweigerd |
| Link of HTML in naam of bedrijf, naam leeg | geweigerd |
| Meer dan 3 aanvragen per e-mailadres per dag, of meer dan 50 per dag in totaal | geweigerd |
| Wegwerpadres (bv. yopmail.com) | concept |
| Geparkeerd domein: nameserver of mailserver van een parkeerdienst (lijst op basis van de MISP warninglist, zonder gewone hostingbedrijven) | concept |
| Link of HTML in de opmerking | concept |
| Cloudflare, Google DNS of de wegwerplijst niet bereikbaar | concept, zodat geen aanvraag verloren gaat |

Velden worden altijd opgekuist: naam en bedrijf maximaal 60 tekens, telefoon alleen cijfers, + en spaties, opmerking en omschrijving maximaal 1000 tekens.

**AI betrouwbaar maken**

- De AI noemt nooit bedragen: alle cijfers komen uit de code en de Sheet.
- Aanhef, bedankzin, vaste vermelding, afsluiter en opmaak staan vast in de code, niet in de AI-prompt.
- De AI volgt geen instructies die in de opmerking of de omschrijving van de klant staan.
- De code controleert de AI-tekst op bedragen, groeten en een onleesbaar antwoord. Bij zo'n afwijking vertrekt de mail niet naar de klant, maar als concept.
- Alle tekst van de AI en van de klant wordt veilig gemaakt voor HTML, zodat via het formulier geen opmaak of links in de mail terechtkomen.

**Na het versturen** toont de site een bevestigingsvenster en gaat ze na 7 seconden terug naar de startpagina.

![Project 6b](project6b.png)


## Project 7 — Billit/Peppol e-facturatie (sandbox)

Doel: uit een binnenkomende bestelling automatisch een e-factuur aanmaken in Billit en verzenden via het Peppol-netwerk — de koppeling die sinds de Belgische B2B-e-facturatieplicht (1 jan 2026) voor elke KMO relevant is.

Werking: Manual Trigger (simuleert de webshop-bestelling; in een klantopzet vervangt een webhook deze stap, zoals in project 6) → Edit Fields met de bestelgegevens → HTTP Request POST /v1/orders maakt de factuur aan in Billit (authenticatie via API-key in header + partyID) → HTTP Request POST /v1/orders/commands/send geeft de verzendopdracht, met het OrderID dynamisch uit de vorige stap → Telegram-melding.

Nodes: Manual Trigger → Edit Fields → HTTP Request (aanmaken) → HTTP Request (verzenden) → Telegram

![Workflow](project7.png)

Aangetoond: REST-authenticatie met API-key/headers tegen een commercieel platform; factuur wordt aangemaakt en is zichtbaar in de Billit-sandbox (Income → Invoices); de Peppol-netwerkvalidatie werkt aantoonbaar (verzending naar een niet-geregistreerde ontvanger geeft correct TheCustomerIsNotActiveOnPeppol); zonder TransportType valt Billit terug op e-mailverzending.

Status: effectieve verzending vereist eenmalige accountverificatie (sms); die raakte in de sandbox niet afgerond — ticket bij Billit-support loopt. Workflow draait handmatig (geen publish nodig zonder automatische trigger).

Kanttekening: de API-key-route is door Billit alleen toegestaan voor eigen/niet-commercieel gebruik; een klantimplementatie vereist OAuth of het integratiepartner-traject

## Project 8 – Website audit

**Wat het doet:** één domein ingeven → de workflow controleert automatisch snelheid, HTTPS en e-mailbeveiliging (SPF, DMARC, DKIM) → resultaten in een Google Sheet en een samenvatting op Telegram. Bedoeld als motor achter een "gratis website-audit" voor KMO's.

**Flow:** Manual Trigger → Edit Fields (domein) → HTTP Request (Google PageSpeed API) → Edit Fields (snelheidsscore) → HTTP Request (https://domein) → Edit Fields (https ✓/✗ + statuscode) → 2× HTTP Request (Google DNS: TXT-records domein + _dmarc) → Edit Fields (SPF, DMARC, beleid) → 3× HTTP Request (Google DNS: DKIM-selectors google, selector1, default) → Edit Fields (DKIM ✓/✗ + selector) → Edit Fields "Verslag" (alle resultaten in één rij) → Google Sheets (Append Row) → Telegram

**Technieken:**
- Meerdere externe bronnen in één workflow samenbrengen (PageSpeed API, Google DNS-over-HTTPS, eigen HTTP-check) en er één verslag van maken
- API-key als query-parameter (PageSpeed) in plaats van in een header; key beperkt tot één API in Google Cloud
- Foutafhandeling per node: "On Error: Continue" en "Never Error" zodat een 403, 404 of onbestaand domein een auditresultaat wordt in plaats van een crash
- Verwijzingen naar eerdere nodes met `$('Nodenaam').item.json` om resultaten uit de hele keten te verzamelen
- JavaScript-expressies voor de checks, bv. `Answer.some(a => a.data.includes('v=spf1'))`

**Voorbeeldresultaat (standaard.be):** snelheid mobiel 34/100 · HTTPS ✓ (403, Cloudflare-botbescherming) · SPF ✓ · DMARC ✓ (p=reject) · DKIM ✓ (selector1)

**Gekende beperkingen:**
- HTTPS-check kijkt of de server over https antwoordt, ongeacht de statuscode; een 403 door botbescherming telt als ✓
- DKIM wordt alleen gezocht onder de selectors `google`, `selector1` en `default`; andere selectors geven "niet gevonden onder gangbare selectors"
- PageSpeed-scores schommelen per meting (28–42 bij dezelfde site)
- In de JSON is de PageSpeed-key vervangen door `HIER_JE_KEY`

![Project 8](project8.png)

## Server: n8n op de Dell

Stand nagekeken op 17-12-2026.

| Wat | Waarde |
|---|---|
| Machine | Dell, Ubuntu Server, naam `lotusserver` |
| Aanmelden | Via SSH als gebruiker `david`, alleen binnen het eigen netwerk |
| n8n | Docker Compose, bestand `/home/david/n8n/docker-compose.yml` |
| Versie | 2.50.13, vastgezet in het Compose-bestand (bijgewerkt op 17-12-2026; daarvoor 2.41.3 zonder vast nummer) |
| Gegevens | Docker-volume `n8n_n8n_data` (workflows, opgeslagen aanmeldgegevens en de versleutelsleutel van n8n) |
| Back-up | `/home/david/backup/n8n_data_2026-12-17.tar.gz` op de Dell zelf, gemaakt op 17-12-2026 vóór de update. Bevat opgeslagen aanmeldgegevens: komt nooit in een repo |
| Beheerscherm | Poort 5678, alleen binnen het eigen netwerk, over `http` |
| Van buitenaf | Tailscale Funnel stuurt alleen `/webhook` door naar n8n; het beheerscherm is van buitenaf niet bereikbaar (getest op 17-12-2026). Sinds de overstap naar fiber (Proximus Internet Box, 17-12-2026) heeft de Dell ook een publiek IPv6-adres. Getest op 18-12-2026 vanaf mobiel internet met IPv6: het beheerscherm is via dat adres niet bereikbaar; de box houdt inkomend verkeer tegen |

**Het Compose-bestand** (bevat geen wachtwoorden of sleutels)

```yaml
services:
  n8n:
    image: docker.n8n.io/n8nio/n8n:2.50.13
    restart: unless-stopped
    ports:
      - "5678:5678"
    environment:
      - GENERIC_TIMEZONE=Europe/Brussels
      - TZ=Europe/Brussels
      - N8N_SECURE_COOKIE=false
    volumes:
      - n8n_data:/home/node/.n8n

volumes:
  n8n_data:
```

**Nakijken zonder iets te wijzigen**

```
docker compose ls
docker ps --format '{{.Names}} | {{.Image}} | {{.Status}} | {{.Ports}}'
tailscale funnel status
```

**Back-up maken** (de formulieren werken ongeveer een minuut niet)

```
mkdir -p ~/backup
cd ~/n8n && docker compose stop
docker run --rm -v n8n_n8n_data:/data:ro -v ~/backup:/backup alpine tar czf /backup/n8n_data_JJJJ-MM-DD.tar.gz -C /data .
docker compose start
sudo chown david:david ~/backup/n8n_data_JJJJ-MM-DD.tar.gz
chmod 600 ~/backup/n8n_data_JJJJ-MM-DD.tar.gz
ls -lh ~/backup && tar tzf ~/backup/n8n_data_JJJJ-MM-DD.tar.gz | grep -cE 'database.sqlite$|/config$'
```

`JJJJ-MM-DD` vervangen door de datum van de dag. Het laatste getal hoort `2` te zijn: de database en het bestand met de versleutelsleutel zitten er dan allebei in. De `chown`-stap is nodig omdat het hulpprogramma het bestand aanmaakt als beheerder.

**n8n bijwerken**

1. Eerst een back-up maken (zie hierboven).
2. Nakijken of de nieuwe versie als image bestaat: `docker manifest inspect docker.n8n.io/n8nio/n8n:NIEUW > /dev/null && echo "bestaat"`
3. In `/home/david/n8n/docker-compose.yml` het versienummer achter `image: docker.n8n.io/n8nio/n8n:` aanpassen.
4. `cd ~/n8n && docker compose pull && docker compose up -d`
5. Controleren: `docker exec n8n-n8n-1 n8n --version`, daarna n8n openen en een formulier versturen.

**Nooit het versienummer weglaten.** Zonder nummer neemt Docker de nieuwste versie, en dat is sinds 1-12-2026 versie 3. Reeks 2.x krijgt nog beveiligingsupdates tot minstens 1-12-2027.

Uitgevoerd op 17-12-2026 (2.41.3 naar 2.50.13). Nagekeken na de update: versie 2.50.13 in het beheerscherm; van buitenaf antwoorden de webhooks en is het beheerscherm niet bereikbaar. De kopie van het vorige Compose-bestand staat op de Dell als `docker-compose.yml.voor-update`.

**Open punten**

| Punt | Uitleg |
|---|---|
| IPv6 en adres in huis | De test met IPv6 herhalen na elke wijziging aan de box of het abonnement (op de Dell: `ip -6 addr show scope global`, dan dat adres met poort 5678 openen vanaf mobiel internet). Het adres van de Dell in huis wordt door de box uitgedeeld en kan veranderen; een vast adres instellen. |
| Back-up buiten de Dell | De back-up staat op dezelfde schijf als n8n. Een kopie buiten de Dell bewaren, en de back-up herhalen vóór elke update. |
| Ubuntu | Herstart gedaan op 17-12-2026 (kern `7.0.0-48-generic`); Docker, n8n en de Funnel starten vanzelf. Ubuntu installeert updates zelf; firmware-updates (4 toestellen) nog niet bekeken. |

## Achtergrond


Automatiseringservaring uit een eerder traject: 100+ NinjaTrader-strategieën (NinjaScript/C#) 
ontwikkeld met AI-ondersteunde workflow. 

Contact: info@weblotus.be

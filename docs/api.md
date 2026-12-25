---
description: "De publieke API van CrediMatch: per bank een prescoring voor een dossier vragen, vanuit uw eigen software."
---

# API voor andere software

Met de API van CrediMatch vraagt uw eigen software, bijvoorbeeld een pakket voor kredietmakelaars, per bank een prescoring
voor een dossier. U krijgt per bank het oordeel, met per regel de reden als code en als zin in het Nederlands en het Frans.

!!! info "Wat CrediMatch bewaart"
    **Niets** van wat u voor een berekening stuurt: het dossier gaat erin, de uitkomst komt eruit. Ook het logboek bewaart
    geen enkele waarde uit het dossier, enkel wie er vroeg, voor welk kantoor, welke banken en welk oordeel.

!!! warning "Een prescoring is een indicatie"
    CrediMatch toetst een dossier aan de gepubliceerde regels van een bank. De bank beslist altijd zelf.

## Toegang

- **Een sleutel** vraagt u aan bij ADM. U geeft hem mee in de kop `X-Api-Key` van elke oproep. Wij bewaren enkel een
  vingerafdruk van de sleutel, dus een verloren sleutel kunnen we niet terugvinden: we trekken hem in en geven een nieuwe.
- **Uw klanten**: elke klant van u heeft bij u een eigen referentie (`klantRef`). ADM koppelt die één keer aan een klant
  in CrediMatch.
- **De limiet** is 60 oproepen per minuut per sleutel.
- **De volledige beschrijving**, leesbaar voor mens en machine, staat in de app op `/scalar` (en als OpenAPI op
  `/openapi/v1.json`).

## De oproepen

| Oproep | Wat ze doet |
|---|---|
| `PUT /api/v1/klanten/{klantRef}/kantoren/{kantoorRef}` | Meldt een kantoor van uw klant aan, of werkt het bij. Twee keer dezelfde oproep geeft hetzelfde kantoor. |
| `POST /api/v1/prescoring` | Toetst één dossier van een aangemeld kantoor bij één of meer banken. |
| `GET /api/v1/banken` | De banken met hun geldende regels, de datum tot wanneer die nagekeken zijn, en hun varianten. |
| `GET /api/v1/woordenlijst` | Alle gegevens van een dossier: code, type, niveau, de benaming in het NL en het FR, en de toegelaten waarden. |
| `PUT /api/v1/klanten/{klantRef}/kantoren/{kantoorRef}/dossiers/{dossierRef}` | Bewaart een dossier in CrediMatch, of werkt het bij. **Gaat per klant open** (zie hieronder). |
| `GET` op hetzelfde adres | Het bewaarde dossier, met de simulaties die er in CrediMatch op gemaakt werden. **Gaat per klant open.** |
| `DELETE` op hetzelfde adres | Zet het dossier in de prullenbak van CrediMatch. |
| `GET /api/v1/klanten/{klantRef}/kantoren/{kantoorRef}/dossiers` | Uw dossiers onder dit kantoor, per pagina, met wat sinds een tijdstip wijzigde. |
| `POST …/dossiers/{dossierRef}/simulaties` | Rekent een prescoring op het bewaarde dossier en bewaart ze als simulatie, per bank. |
| `GET …/dossiers/{dossierRef}/simulaties` | De simulaties op het dossier. |
| `GET …/dossiers/{dossierRef}/documenten` | De documenten van het dossier, zonder inhoud. |
| `GET …/dossiers/{dossierRef}/documenten/{id}` | De inhoud van één document. |
| `POST …/dossiers/{dossierRef}/documenten` | Laadt een document op bij het dossier. |
| `DELETE …/dossiers/{dossierRef}/documenten/{id}` | Haalt een document weg dat u zelf opliet. |

Alle oproepen op een dossier **gaan per klant open** (zie [Een dossier bewaren](#een-dossier-bewaren)).

### Een kantoor aanmelden

Een kantoor rekent pas nadat u het aangemeld hebt. Doe dat bijvoorbeeld wanneer uw klant CrediMatch aanzet.

```http
PUT /api/v1/klanten/hw-001/kantoren/kantoor-7
X-Api-Key: uw-sleutel
Content-Type: application/json

{ "naam": "Kantoor Antwerpen" }
```

U krijgt `201` bij een nieuw kantoor en `200` als het al bestond.

### Een prescoring vragen

```http
POST /api/v1/prescoring
X-Api-Key: uw-sleutel
Content-Type: application/json

{
  "klantRef": "hw-001",
  "kantoorRef": "kantoor-7",
  "toetsdatum": "2026-11-02",
  "banken": [ { "bank": "Elantis", "variant": "standaard" } ],
  "dossier": {
    "dossier":       { "doel": "aankoop", "looptijd_jaren": 25, "rentevoet": 0.035 },
    "kredietnemers": [ { "geboortedatum": "1992-03-14", "netto_maandinkomen": 2600 } ],
    "panden":        [ { "aankoopprijs": 360000, "epc": 210 } ],
    "schijven":      [ { "schijfbedrag": 300000 } ],
    "lasten":        []
  }
}
```

- De codes in het dossier zijn die van `GET /api/v1/woordenlijst`.
- **Een waarde moet exact kloppen.** Bij een gegeven met `waarden` aanvaardt de API enkel die waarden. Bij `formaat: landcode` is het een landcode in hoofdletters, zoals `BE`. `Bediende` of `be` geeft een `400`, ook bij het bewaren van een dossier. Hebt u geen passende waarde, laat het gegeven dan weg.
- **Een getal of datum die niet kan, geeft een `400`:** een negatief getal (behalve bij `epc`), een looptijd buiten 1 tot 40 jaar, een geboortedatum in de toekomst, een rente van `3.5` in plaats van `0.035`. De lijst met problemen zegt waar het staat, bijvoorbeeld `lasten[0].maandlast`. Dat geldt ook bij het bewaren van een dossier.
- **Het eerste pand in `panden` is het pand dat het krediet financiert.** Stuurt u bij een aankoop nog een pand mee, zeg dan bij dat pand met `mee_aangekocht` of de klant het mee aankoopt (`true`) of al heeft en mee in waarborg geeft (`false`). Zonder dat antwoord is het oordeel *niet volledig getoetst*.
- **Een rente en een aandeel zijn een fractie:** `0.035` is 3,5 %.
- Staat een kredietgever niet bij de `waarden`, stuur dan `andere`.
- **Een gegeven dat u niet kent, laat u weg.** Dat is geen fout: de bank krijgt dan het oordeel *niet volledig getoetst*,
  met de reden.
- Zonder `toetsdatum` toetst CrediMatch op vandaag. Zonder `banken` toetst het bij alle banken die uw klant aan heeft staan.
- **Bij Record vraagt een eigen `rentevoet` met een variabel rentetype ook de formule** (`tarief.formule` in de vraag). Zonder formule krijgt die bank *niet volledig getoetst*, met een reden met de code `formule`: de toets van het levensminimum hangt ervan af.
- **Een `rentevoet` in het dossier wint, bij elke bank.** Laat u ze weg, dan rekent elke bank met de rente uit haar eigen tarief dat op de
  toetsdatum geldt.
- Per bank kiest u eventueel met `tarief` een `formule`, de `voorwaardenUit` die u uitzet, en een trede `commercieel`. De codes staan in het
  antwoord, onder `formules`, `voorwaarden` en `commercieel`.
- **Een looptijd mag een deel van een jaar zijn:** `17.5` is 210 maanden. De banken publiceren in hele jaren, dus wordt een positief oordeel dan menselijk oordeel. Telt de looptijd geen heel aantal maanden, zoals `17.3`, dan is het dossier niet volledig getoetst. Ook `looptijdJaren` in een antwoord kan dus een getal met decimalen zijn.
- **Een schijf kan alles wat het dossier kan:** `schijf_looptijd_jaren`, `schijf_rentetype`, `schijf_aflossing`, `schijf_rentevoet` en `schijf_maximale_rentevoet`. Leeg betekent: zoals op het dossier. Per schijf kiest u de formule met `tarief.formulesPerSchijf`, in de volgorde van de schijven; `null` op een plaats is wat `formule` zegt, of wat bij het rentetype hoort.

### Het antwoord

Per bank:

| Veld | Wat het is |
|---|---|
| `oordeel` | `positief`, `positief onder voorwaarden`, `menselijk oordeel`, `niet volledig getoetst` of `weigering` |
| `regelsVanHetOordeel` | de regels die het oordeel bepalen |
| `regels` | elke regel, met haar `stand` (bv. `voldaan`, `overtreden`, `onbekend`), haar `niveau`, de `redenen` als code, en de zin in `spoorNl` en `spoorFr` |
| `kerncijfers` | de cijfers die de bank berekent, zoals de schuldratio en de quotiteit |
| `regelversie` en `nagekekenTot` | welke versie van de regels gebruikt werd, en tot wanneer ze nagekeken zijn |
| `tarief` | de rente van die bank, met haar opbouw en de maandlast (zie hieronder) |

Daarbij de **versies** (de motor en de instellingen van uw klant), de banken die uw klant **uitgezet** heeft, en de
**invoer** zoals CrediMatch ze las, zodat u een uitkomst later kunt nalezen. Beslis altijd op de codes; de zinnen zijn er
om te tonen.

### Het blok tarief

De getallen in dit voorbeeld zijn verzonnen. Een rente is een fractie: 0,0352 is 3,52 %.

```json
"tarief": {
  "bron": "tarief",
  "versie": "Fictief",
  "rentevoet": 0.0352,
  "maximaleRentevoet": null,
  "rentetype": "vast",
  "eersteMaandlast": { "waarde": 1496.16, "redenen": [] },
  "maximaleMaandlast": null,
  "volgensTarief": { "formule": "vast", "looptijdJaren": 25, "basisrente": 0.0360, "rentevoet": 0.0352, "zonderVoorwaarden": 0.0357, "opbouw": [] },
  "formule": "vast",
  "formules": [],
  "voorwaarden": [],
  "commercieel": null,
  "dossierkosten": null,
  "meldingen": [],
  "probleem": null
}
```

- **`bron` is de code om op te beslissen:** `tarief`, `eigen_rentevoet` (die stond in het dossier en wint; `volgensTarief` staat er dan ter
  informatie bij) of `geen` (de toets mist de rente, en `probleem` zegt waarom).
- `rentevoet`, `maximaleRentevoet` en `rentetype` zijn wat de toets kreeg. Samen met de `invoer` is een uitkomst zo na te rekenen.
- Wat niet bestaat, is geen fout van de vraag: een onbekende formule geeft de bron `geen` met de reden in `probleem`, en een onbekende voorwaarde
  of korting staat in `meldingen`. Een bank of variant die niet bestaat, blijft een `400`.
- `commercieel` blijft binnen het plafond dat uw klant instelde. Erboven rekent CrediMatch het plafond, en `meldingen` zegt dat.
- **Vanaf twee schijven** staat de rente per schijf in `schijven`, met per schijf `schijf`, `bedrag`, `looptijdJaren`, `rentevoet`, `maximaleRentevoet`, `rentetype`, `eersteMaandlast`, `volgensTarief`, `formule` en `formules`. `rentevoet`, `maximaleRentevoet`, `rentetype` en `formule` bovenaan zijn dan leeg zodra de schijven verschillen, `volgensTarief` bovenaan is altijd leeg, en `eersteMaandlast` en `maximaleMaandlast` zijn het totaal. Bij één schijf is `schijven` leeg.
- Er staat nooit een commissie in. Elke rente is indicatief: de bank beslist.

### Een dossier bewaren

!!! warning "Gaat per klant open"
    CrediMatch neemt voor een klant pas dossiers aan wanneer de verwerkersovereenkomst geregistreerd is en de klant een
    bewaartermijn heeft. Tot dan geven deze twee oproepen voor die klant `403 dossier_api_dicht`. Rekenen met
    `POST /api/v1/prescoring` kan wel: dat bewaart niets.

Met een bewaard dossier kan de makelaar in CrediMatch simulaties maken, en leest u die terug.

```http
PUT /api/v1/klanten/hw-001/kantoren/kantoor-7/dossiers/dossier-1234
X-Api-Key: uw-sleutel
Content-Type: application/json

{
  "omschrijving": "Aankoop woning",
  "dossier": { "dossier": {}, "kredietnemers": [], "panden": [], "schijven": [], "lasten": [] }
}
```

- `dossierRef` is uw eigen referentie. Dezelfde oproep twee keer geeft hetzelfde dossier: `201` de eerste keer, daarna
  `200`. Het dossier staat in het formaat van de woordenlijst, zoals bij de prescoring.
- Zet **geen persoonsgegevens** in de omschrijving. Zonder omschrijving heet het dossier "Dossier" gevolgd door uw
  referentie.
- U bent de enige die het dossier wijzigt: in CrediMatch is het enkel leesbaar. Een dossier verhuist niet naar een ander
  kantoor. Zet u het in de prullenbak (`DELETE`), dan kan het kantoor het in CrediMatch terugzetten.
- `GET` op hetzelfde adres geeft het dossier met zijn `simulaties`: per simulatie de bank, het bedrag, de looptijd, het
  oordeel en de volledige `uitkomst`, in hetzelfde formaat als een uitkomst van de prescoring.

### Een simulatie bewaren

Zoals **Bewaar als simulatie** in CrediMatch: CrediMatch rekent op het dossier zoals u het bewaarde, en bewaart per bank een simulatie.

```http
POST /api/v1/klanten/hw-001/kantoren/kantoor-7/dossiers/dossier-1234/simulaties
X-Api-Key: uw-sleutel
Content-Type: application/json

{
  "banken":   [ { "bank": "Elantis" } ],
  "aanvraag": [ { "bedrag": 280000, "looptijdJaren": 20 } ]
}
```

- Alles is facultatief. Zonder `banken` rekent CrediMatch bij alle banken die uw klant aan heeft staan; per bank kiest u zoals bij de prescoring een
  `variant` en een `tarief`. Zonder `toetsdatum` toetst CrediMatch op vandaag.
- Met `aanvraag` rekent de simulatie met een ander bedrag of een andere looptijd, schijf per schijf in de volgorde van de schijven van het dossier.
  Het bewaarde dossier verandert daardoor niet. Zonder `aanvraag` geldt wat in het dossier staat.
- U krijgt `201` met de bewaarde simulaties. `GET …/simulaties` geeft ze later terug, de nieuwste eerst, ook die de makelaar in CrediMatch maakte.
- Wijzigt het dossier terwijl CrediMatch rekent, dan wordt er niets bewaard: `409 dossier_intussen_gewijzigd`. Vraag de simulatie dan opnieuw.

### Dossiers ophalen die wijzigden

```http
GET /api/v1/klanten/hw-001/kantoren/kantoor-7/dossiers?gewijzigdSinds=2026-11-27T08:00:00Z&aantal=50
X-Api-Key: uw-sleutel
```

- U krijgt uw dossiers onder dit kantoor, het langst ongewijzigde eerst. Per dossier staat er `gewijzigdOp`: de laatste wijziging van het dossier
  of de laatste simulatie erop, wat het laatst kwam. Zo ziet u ook een nieuwe simulatie van de makelaar.
- `aantal` ligt tussen 1 en 200 (standaard 50). Staat er in het antwoord een `volgende`, geef die dan onveranderd mee als `cursor` voor de volgende
  pagina. Zonder `volgende` was dit de laatste pagina.
- Een dossier in de prullenbak staat er niet in.

### Een dossier verwijderen

`DELETE` op het adres van het dossier zet het in de prullenbak van CrediMatch: het blijft bewaard, en het kantoor kan het daar terugzetten. Dezelfde
oproep nog eens geeft opnieuw `204`. Definitief wissen gebeurt enkel in CrediMatch zelf (zie [Dossiers](dossiers.md)).

### Documenten

Een document opladen gaat als formulier (`multipart/form-data`), met het bestand in het veld `bestand` en uw eigen referentie in `documentRef`:

```http
POST /api/v1/klanten/hw-001/kantoren/kantoor-7/dossiers/dossier-1234/documenten
X-Api-Key: uw-sleutel
Content-Type: multipart/form-data; boundary=grens

--grens
Content-Disposition: form-data; name="documentRef"

loonfiche-2026-10
--grens
Content-Disposition: form-data; name="categorie"

loonfiche
--grens
Content-Disposition: form-data; name="bestand"; filename="loonfiche.pdf"
Content-Type: application/pdf

(de inhoud van het bestand)
--grens--
```

- `documentRef` werkt zoals `dossierRef`: dezelfde referentie met dezelfde inhoud geeft hetzelfde document (`200`), de eerste keer `201`. Met een
  **andere inhoud** krijgt u `409 document_andere_inhoud`: CrediMatch vervangt nooit stil een document. Haal het eerst weg, of gebruik een nieuwe
  referentie.
- Een document is hoogstens 20 MB. Het wordt versleuteld bewaard, zoals een document dat de makelaar in CrediMatch oplaadt. Zet geen
  persoonsgegevens in `documentRef`.
- `GET …/documenten` geeft alle documenten van het dossier, zonder inhoud: per document de `naam`, de `soort`, de `grootte`, de `categorie`, de datum,
  en `van`: `credimatch` als de makelaar het in CrediMatch opliet, anders uw code. `GET …/documenten/{id}` geeft de inhoud; elke download staat in het
  actielogboek van CrediMatch.
- **Wie een document opliet, haalt het weg.** U haalt met `DELETE …/documenten/{id}` enkel uw eigen documenten weg (`204`, ook als het al weg was). Een
  document van een ander geeft `403 document_niet_van_afnemer`. Omgekeerd kan de makelaar in CrediMatch uw documenten niet verwijderen.

## Fouten

Elke fout heeft een vaste `code` en een `melding`; bij een `400` ook de lijst van alle problemen tegelijk.

| Status | Code | Wanneer |
|---|---|---|
| 400 | `vraag_ongeldig` | een onbekende code, een waarde die niet toegelaten is, een verkeerd type, een onbekende bank of variant |
| 401 | `sleutel_ongeldig` | geen sleutel, een onbekende of een ingetrokken sleutel |
| 403 | `kantoor_niet_aangemeld` | het kantoor is niet door u aangemeld |
| 403 | `dossier_api_dicht` | dossiers bewaren staat voor deze klant nog dicht |
| 404 | `klant_niet_gekoppeld` | uw `klantRef` is bij CrediMatch nog niet aan een klant gekoppeld |
| 404 | `dossier_onbekend` | er is geen dossier met die `dossierRef` onder dit kantoor |
| 409 | `dossier_ander_kantoor` | het dossier staat onder een ander kantoor; het verhuist niet |
| 409 | `dossier_gearchiveerd` | het dossier staat in de prullenbak van CrediMatch; het kantoor kan het daar terugzetten |
| 409 | `dossier_intussen_gewijzigd` | het dossier wijzigde terwijl CrediMatch een simulatie rekende; er is niets bewaard |
| 409 | `dossier_ongeldig` | het bewaarde dossier past niet meer in de woordenlijst; stuur het opnieuw met `PUT` |
| 404 | `document_onbekend` | er is geen document met dat id bij dit dossier |
| 409 | `document_andere_inhoud` | er staat al een document met die `documentRef`, met een andere inhoud |
| 403 | `document_niet_van_afnemer` | u probeert een document weg te halen dat u niet zelf opliet |
| 413 | `document_te_groot` | het document is groter dan 20 MB |
| 503 | `documenten_niet_beschikbaar` | documenten bewaren is op deze omgeving van CrediMatch nog niet ingesteld |
| 410 | `dossier_gewist` | het kantoor heeft dit dossier definitief gewist; het wordt niet opnieuw aanvaard |
| 429 | `te_veel_oproepen` | meer dan 60 oproepen in een minuut met deze sleutel |

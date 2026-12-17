# Pluxee

Deze handleiding beschrijft hoe u **maaltijdcheques** (maaltijdvouchers) bij **[Pluxee](https://www.pluxeegroup.com)** (vroeger Sodexo) kunt bestellen via de LBRP Cloud.

De flow is **uitgaand**: het legacy-pakket (BelcoFin) genereert per aangever en per maand een `VouchersOrder` XML-bestand en verstuurt het naar de cloud. De cloud **valideert** het bestand, **bewaart** het in de database van de organisatie, zet het **klaar** op de LBRP SFTP en schuift het via een achtergrondtaak **door** naar de SFTP van Pluxee (`sftp.pluxee.be`, map `\in`). Pluxee antwoordt met een `VouchersReceipt`-antwoordbestand (`VR-…`) waarin de bestelling **aanvaard** (ACC) of **geweigerd** (REF) wordt.

## 1. Voorbereiding

- Voer alle testen uit in de **DEV**-omgeving ([https://abfapi.dev.corpgroup.site](https://abfapi.dev.corpgroup.site/swagger)).
- De organisatie heeft een **database** nodig.
- Activeer de **Pluxee-applicatie** op de organisatie. De volgende `Request` activeert de applicatie:

   ```json
   {
     "applicationType": 4194304,
     "enabled": true  # bevat de huidige waarde van de applicatie
   }
   ```

- Rollen: **versturen** vereist de rol **Editor**, de **lijst** en het **downloaden** vereisen de rol **Viewer**, **verwijderen** de rol **Editor**. Het abonnement is **Free** — er is geen betaald plan nodig.
- In de **DEV**-omgeving moet de instelling `PluxeeTestEmail` ingevuld zijn: daar worden de verstuurde testbestanden per e-mail naartoe gestuurd (er wordt nooit rechtstreeks naar Pluxee verstuurd buiten productie). Zonder dit adres mislukt de volledige verzending.

## 2. Bestandsformaat

- **Bestelling**: het root-element van het bestand is `VouchersOrder`. **Antwoord**: het root-element is `VouchersReceipt`.
- **Bestandsnaam** van een bestelling: `VO-SO-EEEEEEEEEE-AAAAMMJJ-M-SSSS.XML` waarbij `SO` de aanbiedercode is, `EEEEEEEEEE` het ondernemingsnummer van de **verzender**, `AAAAMMJJ` de datum, `M` de mode (**R** = reëel, **T** = test) en `SSSS` een uniek volgnummer. Het antwoordbestand heeft dezelfde naam met `VO` vervangen door `VR`.
- De cloud **valideert** het bestand vóór het wordt bewaard (formaat **v3.1** van de Pluxee-handleiding). De belangrijkste regels:

| Regel | Waarde |
|---|---|
| Ondernemingsnummer (`CompanyId`) | Belgisch: `[0-1]` + 9 cijfers; buitenlands: begint met een letter |
| Talen (`Language`) | `NL`, `FR`, `DE`, `EN` |
| Datums (`ExpectedDeliveryDate`, `CreationDate`) | formaat `yyyy-MM-dd` |
| Aanspreek titels (`Title`) | 1 (mevrouw), 2 (juffrouw), 3 (mijnheer), 4 (genderneutraal) |
| `ActionCode` | `c` (create), `u` (update), `d` (delete) |
| Adres-verwijzingen | `CompanyAddress` en de order-adressen moeten verwijzen naar een bestaande `CustomerAddress.AddressId` in hetzelfde bestand |
| Minimaal | minstens 1 `CustomerAddress` en 1 `Beneficiary` met een `Order` |
| Order | `Product` verplicht (maaltijdcheque elektronisch = `MVE`), `Quantity` groter dan 0 |

- LET OP 💡: **nulbestellingen** (`Quantity = 0`, bv. een kaart aanvragen of een correctie op de werkgeversbijdrage) worden door de huidige validatie **geweigerd** — verstuur enkel normale bestellingen.

## 3. Versturen

<img src="../post.png" alt="post.png" /> [/pluxee/document/send](https://abfapi.dev.corpgroup.site/swagger/index.html)

- `POST` met **`multipart/form-data`**: één of meerdere `.xml`-bestanden in het formulierveld `xmlFiles` (max 50 MB per bestand).
- Het endpoint staat **niet** in de Swagger UI (het is bewust verborgen) — gebruik de knop in de **Pluxee**-pagina van het frontend of het legacy-pakket (BelcoFin: *Connect → Maaltijdcheques bestellen*), of een `curl`:

   ```bash
   curl -X POST "https://abfapi.dev.corpgroup.site/pluxee/document/send" \
        -H "Authorization: Bearer <AccessToken>" \
        -H "X-Api-Key: <ApiKey>" \
        -H "X-OrgId: <Organization Guid>" \
        -F "xmlFiles=@VO-SO-0403167335-20260131-T-0001.XML"
   ```

- De response is een `GeneralCombinedResponse` met per bestand een succes of fout:

   ```json
   {
     "failures": [],
     "successes": [
       {
         "messages": [
           "VO-SO-0403167335-20260131-T-0001.XML",
           "Pluxee 0195ec7a-… OK"
         ]
       }
     ]
   }
   ```

- Een bestand dat niet door de validatie komt, komt terug in `failures` met de foutmeldingen uit de validator — er wordt dan niets bewaard of verstuurd.

## 4. Verwerking per omgeving

- **DEV (niet-productie)**: het bestand wordt **per e-mail** verstuurd naar de adressen uit `PluxeeTestEmail` (afzender `pluxee@…`). De status wordt meteen **Sent** (mail gelukt) of **Failed**. Er wordt **geen** achtergrondtaak aangemaakt en er gaat niets naar Pluxee zelf.
- **PRD (productie)**: het bestand wordt op de LBRP SFTP gezet, de status wordt **Pending** en er wordt een **PluxeeOutboundService**-taak aangemaakt die het bestand doorschuift naar de map `\in` van `sftp.pluxee.be` (met de **REN**-methode: uploaden als `.tmp` en hernoemen naar `.xml`). Eens doorgestuurd wordt de status **Sent**.

  LET OP 💡: het **automatisch doorschuiven naar Pluxee** staat nog in ontwikkeling — in productie blijft een verstuurd bestand op **Pending** staan tot deze stap actief is. Test de volledige keten eerst in DEV via de e-mail-flow.

- Eens Pluxee het bestand verwerkt, plaatst het een **antwoordbestand** in de map `\out`: het `OrderState`-veld (`ACC`/`REF`) zet de status van het document op **Accepted** of **Refused**. Het automatisch inlezen van deze antwoordbestanden (**PluxeeInboundService**, gepland om het half uur) staat nog in ontwikkeling — tot die actief is, ziet u de antwoordbestanden enkel bij Pluxee zelf.

## 5. Resultaat controleren

Als alles correct is verwerkt, vindt u de documenten terug in het **Pluxee**-grid van de organisatie:

- tab **"Out"**: de verstuurde **bestellingen** (`VouchersOrder`);
- tab **"In"**: de **antwoordbestanden** (`VouchersReceipt`).

Daarnaast kunt u de bestanden downloaden om ze te controleren.

### 5.1 Lijst

<img src="../get.png" alt="get.png" /> [/pluxee/document](https://abfapi.dev.corpgroup.site/swagger/index.html#/%F0%9F%87%A7%F0%9F%87%AApluxee/get_pluxee_document)

### 5.2 Verwijderen

<img src="../delete.png" alt="delete.png" /> [/pluxee/document/{id}](https://abfapi.dev.corpgroup.site/swagger/index.html#/%F0%9F%87%A7%F0%9F%87%AApluxee/delete_pluxee_document__id_)

### 5.3 Downloaden

<img src="../get.png" alt="get.png" /> [/pluxee/document/view/{documentId}](https://abfapi.dev.corpgroup.site/swagger/index.html)

- Geeft het bewaarde bestand terug als een download (`application/octet-stream`). Ook dit endpoint staat niet in de Swagger UI.

## 6. Statussen

De status van een document (`DocumentState`) doorloopt de volgende waarden:

| Status | Betekenis |
|---|---|
| `None` | Geen status (default) |
| `Pending` | Bewaard en op SFTP gezet — wacht op de doorschuif-taak (enkel productie) |
| `Sent` | Doorgestuurd (in DEV: de test-e-mail is verstuurd) |
| `Accepted` | Pluxee heeft de bestelling **aanvaard** (antwoord `ACC`) |
| `Refused` | Pluxee heeft de bestelling **geweigerd** (antwoord `REF` — zie `ValidationErrors`) |
| `Failed` | Verwerking mislukt (bv. de test-e-mail of de SFTP-upload) |

De vlag `Processed` markeert documenten die door de klant werden afgehandeld.

## 7. Endpoints

| Endpoint | Methode | Rol | Beschrijving |
|---|---|---|---|
| `/pluxee/document` | GET | Viewer | lijst (`PagedResponse`, filter `DocumentType`) |
| `/pluxee/document/{id}` | DELETE | Editor | verwijderen |
| `/pluxee/document/send` | POST (multipart) | Editor | versturen van XML-bestanden |
| `/pluxee/document/view/{documentId}` | GET | Viewer | downloaden van het bewaarde bestand |

Zie voor de algemene request-headers (`X-Api-Key`, `Authorization`, `X-OrgId`) en de algemene responsen de [hoofdpagina](../README.md).
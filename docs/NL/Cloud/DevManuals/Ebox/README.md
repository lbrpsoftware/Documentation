# eBox testen

Deze handleiding beschrijft hoe u de verwerking van inkomende berichten via **eBox** kunt testen.

eBox is **inbound-only**: berichten worden uit **[e-Box Enterprise](https://www.eboxenterprise.be)** gelezen op basis van een **mandaat** dat de klant valideert in **[Mahis](https://www.socialsecurity.be/site_nl/employer/applics/mahis/index.htm)**. Er wordt nooit iets gepubliceerd. De aanroepen gebruiken 1 globale OAuth-client met certificaat (beheerd via **[ChaMan](https://chaman.socialsecurity.be)**).

## 1. Voorbereiding

- Maak in de **DEV**-omgeving een **nieuwe organisatie** aan met het **eigen btw-nummer** waarvoor een gevalideerd **e-Box-mandaat** voor onze Service Provider bestaat. Er worden in **SIM** geen test-btw-nummers uitgegeven, dus we gebruiken de SIM-omgeving niet: we testen op de **productie**-omgeving van e-Box met 1 bepaald eigen btw-nummer. Het mandaat leeft in **Mahis** en wordt door e-Box zelf afgedwongen: zonder (gevalideerd) mandaat antwoordt e-Box **403 Forbidden**.
- Dit kan dankzij de **First**-bit: de productie-poll moet eerst gelopen hebben zodat daar alles binnenkomt (de volledige synchronisatie). Daarna haalt elke poll enkel nog de **ongelezen** berichten op. Zie [Volledige synchronisatie](#2-volledige-synchronisatie).
- Vul het **btw-nummer** van de organisatie in. Het wordt **ongewijzigd** gebruikt in de `On-Behalf-Of-Enterprise-Number` header van elke e-Box aanroep. Een organisatie zonder btw-nummer wordt overgeslagen.
- Activeer de **eBox-applicatie** op de organisatie. De volgende `Request` activeert de applicatie:

   ```json
   {
     "applicationType": 8388608,
     "enabled": true  # bevat de huidige waarde van de applicatie
   }
   ```

- De organisatie heeft een **database** nodig, of een gekoppelde **boekhouder**-organisatie met een database. Zonder database én zonder boekhouder wordt de organisatie overgeslagen (de berichten blijven gewoon in e-Box staan — er gaat niets verloren).

LET OP 💡: Veel van de Test Scenario's gebruiken de Processor, de Rapport en de Mcp Server. Deze dienen in de DEV-omgeving omhoog te staan.

## 2. Volledige synchronisatie

De mandaatstatus wordt bijgehouden in de **EboxMandateStatus** Setting (code **121**), als de numerieke waarde van `EboxMandateStatusEnum` (de waarden zijn bits en kunnen gecombineerd worden):

| Bit | Waarde | Betekenis |
|---|---|---|
| `First` | 1 | De e-Box van de organisatie werd al minstens 1 keer geraadpleegd |
| `Pending` | 2 | Het mandaat is nog niet gecontroleerd |
| `Validated` | 4 | Het mandaat is geldig |
| `Invalid` | 8 | Er is geen (gevalideerd) mandaat (403) |

- Zonder **First**-bit haalt de volgende poll **alle** berichten op (de volledige synchronisatie, `read = null`). Met **First**-bit worden enkel nog **ongelezen** berichten opgehaald.
- De Setting moet dus **2** (`Pending`) zijn voor een volledige synchronisatie. Nieuwe organisaties worden automatisch met **2** geseed.
- Na de eerste geslaagde poll schrijft de Processor **First | Validated** (**5**) weg. Alle volgende polls zijn dan ongelezen-only.
- Een **403** zet de status op **Invalid** (de **First**-bit blijft behouden) en verstuurt maximaal 1 mail per btw-nummer per dag naar `ebox@corpgroup.site`. Zodra het mandaat in **Mahis** is gevalideerd, wordt dit bij de volgende run automatisch opgepikt.
- Om opnieuw een volledige synchronisatie af te dwingen, zet u de Setting terug op **2**:

   ```json
   {
     "code": 121,
     "value": "2"
   }
   ```

## 3. Moet de EboxMessage-tabel leeg zijn?

**Nee.** De verwerking is **idempotent** en vereist geen lege tabel:

- Elk bericht wordt gezocht op het paar (`VatNumber`, `MessageId`). Bestaande rijen met de status **Downloaded** worden overgeslagen en nooit opnieuw gedownload (downloaden markeert het bericht als gelezen in e-Box zelf).
- Rijen in de status **Pending** of **Failed** worden bijgewerkt en opnieuw geprobeerd.
- Enkel wanneer u eerder gedownloade berichten opnieuw wilt ophalen, verwijdert u best de rijen **én** de bestanden op SFTP (`/{organizationId}/EBOX/{btw-nummer}`). Bestaande bestandsnamen worden namelijk nooit overschreven: ze veroorzaken EXISTS-fouten en de rij krijgt de status **Failed**.

## 4. Processor starten

- Start een **EboxInboundService**-job. De taak staat standaard gepland om de 6 uur.

## 5. Resultaat controleren

Als alles correct is verwerkt, vindt u de berichten nu in het **eBox**-grid van de organisatie (of van de gekoppelde **boekhouder**, gefilterd op `VatNumber`).

### 5.1 Lijst

<img src="../get.png" alt="get.png" /> [/ebox/document](https://abfapi.dev.corpgroup.site/swagger/index.html#/%F0%9F%87%A7%F0%9F%87%AAebox/get_ebox_document)

### 5.2 Bekijken

<img src="../get.png" alt="get.png" /> [/ebox/document/view/{documentId}](https://abfapi.dev.corpgroup.site/swagger/index.html#/%F0%9F%87%A7%F0%9F%87%AAebox/get_ebox_document_view__documentId_)

- Geeft **alle bestanden** van het bericht terug als 1 JSON-response (de hoofdinhoud eerst).

### 5.3 Downloaden

<img src="../get.png" alt="get.png" /> [/ebox/document/download/{documentId}](https://abfapi.dev.corpgroup.site/swagger/index.html#/%F0%9F%87%A7%F0%9F%87%AAebox/get_ebox_document_download__documentId_)

- Bij meerdere bestanden (body en bijlagen) krijgt u 1 zip-bestand terug.

### 5.4 Vlag `Processed` aanzetten

<img src="../get.png" alt="get.png" /> [/ebox/document/process/{documentId}](https://abfapi.dev.corpgroup.site/swagger/index.html#/%F0%9F%87%A7%F0%9F%87%AAebox/get_ebox_document_process__documentId_)

- Zet de vlag `Processed` op `true`: de legacy-client roept dit aan nadat de bestanden van onze SFTP zijn opgehaald.

De bestanden (body en bijlagen) staan op SFTP in `/{organizationId}/EBOX/{btw-nummer}` als `{messageIdentity}_{index:00}{ext}`. Index `00` is de hoofdinhoud.

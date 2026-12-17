# Conversion (PDF <-> UBL) met AI

Via menu **UBL** > **Conversion (PDF <-> UBL)** opent u het venster <ins>Convert To UBL</ins>. Hiermee laat u de AI van het LBRP Cloud platform facturen omzetten tussen formaten:

- een <ins>PDF</ins> (of een afbeelding, <ins>.png</ins> / <ins>.jpg</ins>) omzetten naar een UBL-bestand (<ins>.xml</ins>);
- een UBL-bestand omzetten naar een PDF.

## Send (omzetten aanvragen)

- Kies eerst het <ins>AI-model</ins> voor de conversie (de lijst wordt automatisch uit de cloud geladen; is er geen verbinding, dan blijft de lijst leeg).
- Kies links de <ins>Directory te verwerken UBL</ins> en selecteer de bestanden die u wilt omzetten. Met de vinkjes <ins>UBL (.xml)</ins>, <ins>PDF</ins> en <ins>Afbeeldingen</ins> filtert u op bestandstype.
- Voeg de selectie toe aan de lijst en klik op <ins>Send to Conversion Tool</ins>. De bestanden worden naar de cloud gestuurd en de conversie start.

## Converts (opvolgen)

Op de tab <ins>Converts</ins> volgt u de conversies op:

- <ins>State</ins>: filter op <ins>Pending</ins> (in behandeling), <ins>Processed</ins> (afgerond) of <ins>Failed</ins> (mislukt).
- <ins>From date</ins> / <ins>To date</ins>: de periode waaruit de conversies worden getoond (standaard 2 dagen terug tot vandaag). Met <ins>Previous month</ins> / <ins>Next month</ins> schuift u de volledige periode één maand terug of vooruit. De periode is beperkt tot maximum 31 dagen per ophaalactie.
- <ins>Refresh</ins>: de lijst vernieuwen.
- <ins>View</ins>: het antwoord van de geselecteerde conversie bekijken (hetzelfde als dubbelklikken op een rij). Voor een <ins>Peppol Repair</ins>-conversie opent de Peppol-validatiefiche met de resultaten; bij andere conversies ziet u het antwoord in een leesvenster.
- <ins>Download</ins>: het resultaat van een conversie downloaden naar uw UBL-map. Zonder aangevinkte rijen wordt de rij gebruikt waarop de cursor staat.
- <ins>Delete</ins>: een conversie uit de lijst verwijderen. Zonder aangevinkte rijen wordt de rij gebruikt waarop de cursor staat.

Met de knop <ins>Api-Keys</ins> beheert u de API-sleutels van de cloudverbinding.

---

[Terug naar het UBL-overzicht](../README.md)

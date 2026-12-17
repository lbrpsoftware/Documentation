# Inlezen UBL bestanden (inboeken)

Via menu **UBL** > **Inlezen UBL Bestanden** opent u het venster <ins>UBL facturen</ins>. Hier leest u de klaarstaande facturen in en boekt u ze in de dagboeken.

- Links staat de lijst met de UBL-bestanden die wachten op verwerking, met per bestand het voorgestelde <ins>dagboek</ins> en de <ins>periode</ins>.
- Selecteer één of meer bestanden. Met <ins>Alles selecteren</ins> en <ins>Selectie wissen</ins> zet u de selectie in één keer aan of uit.
- Met <ins>Alle dagboeken wijzigen</ins> wijzigt u in één keer het dagboek van alle geselecteerde facturen (bijvoorbeeld alles naar het dagboek aankopen).
- Voor het geselecteerde bestand ziet u rechts de <ins>Info factuur</ins>: dagboek, datum, nummer, periode en bedrag. U past deze waarden aan vóór het inboeken. Bij <ins>Fout</ins> verschijnt meteen de reden wanneer de factuur niet kan worden ingeboekt: bijvoorbeeld als het bestand niet gelezen kon worden, het document reeds bestaat, er nog geen klant of leverancier is geselecteerd, de munt of koers ontbreekt of de BTW-aangifte voor de periode al is ingediend. De melding verdwijnt vanzelf zodra u het probleem corrigeert, bijvoorbeeld door de klant of leverancier aan te duiden.
- Controleer de herkende <ins>leverancier of klant</ins> (naam, adres, BTW nummer). Met <ins>KBO</ins> zoekt u de onderneming op het KBO-nummer; bestaat de relatie nog niet, dan kunt u ze aanmaken. Met <ins>Tel.</ins> en <ins>E-mail</ins> vult u de contactgegevens aan.
- Bij <ins>Rek. nr</ins> staat de uitsplitsing van de factuurlijnen: rekeningnummer, omschrijving, BTW-code, percentage en totaal BTW.
- <ins>PDF</ins>: het bij de factuur horende PDF-bestand bekijken.
- <ins>Verplaatsen</ins>: het geselecteerde bestand verplaatsen, bijvoorbeeld naar de map <ins>later te verwerken</ins>.
- <ins>Facturen inboeken</ins>: de geselecteerde facturen in het gekozen dagboek en de periode inboeken. Afhankelijk van de UBL-instellingen wordt daarna meteen het volgende bestand geopend.
- In het venster <ins>Fouten bij inlezen</ins> ziet u de bestanden die niet ingeboekt konden worden, met de reden.
- Tijdens het inboeken wordt het venster <ins>UBL facturen</ins> geminimaliseerd. Zijn alle facturen goed ingeboekt, dan sluit het venster; blijven er fouten over, dan komt het venster vanzelf terug op zijn normale grootte. Het venster opent telkens opnieuw in zijn laatste normale grootte en positie, ook als het de vorige keer geminimaliseerd werd afgesloten.

Ingeboekte facturen worden automatisch naar de <ins>map met verwerkte facturen</ins> verplaatst.
Reeds ingeboekte UBL's worden in de lijst in het rood aangeduid met de melding dat het document reeds bestaat en kunnen niet opnieuw geselecteerd worden. Deze controle herkent ook kredietnota's, verschillen in hoofd- en kleine letters in de referte, bedragen met meer dan twee decimalen en UBL-bestanden die eerder werden ingeboekt, ook als u bij het inboeken datum of bedrag wijzigde. Ook om een andere reden rood aangeduide lijnen (bijvoorbeeld ontbrekende klant of leverancier, munt of koers) kunt u niet selecteren; de reden leest u meteen in het veld <ins>Fout</ins> bij de Info factuur.

Lukt het verplaatsen naar de map met verwerkte facturen niet, dan verschijnt er een foutmelding met de reden (bijvoorbeeld een ontbrekende map in de UBL-instellingen of een bestand dat niet gevonden of vergrendeld is) en blijft het bestand in de lijst staan. Bij het opnieuw inlezen wordt het bestand dan in het rood aangeduid zodat het niet per ongeluk nogmaals wordt ingeboekt.


Zie ook de [UBL-instellingen](../Settings/README.md) voor de mappenstructuur en de opties die tijdens het inlezen gelden.

## Oud handboek

De oudere, uitgebreide handleiding voor dit scherm (met schermafbeeldingen van de instellingen, de mappenstructuur en het inlezen van UBL-bestanden) vindt u in [Book/README.md](../Book/README.md).

---

[Terug naar het UBL-overzicht](../README.md)

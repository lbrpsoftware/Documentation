# Desktop - AccoWin - Parameters

## 1. Inleiding

Het menu **Parameters** bevat de instellingen van **AccoWin** en de koppelingen met andere programma's. De meeste instellingen gelden voor alle dossiers; enkele stelt u per dossier in bij [Dossiers beheren](../BackupDatabase/README.md).

## 2. Taal en weergave

- **Taal**: schakelt de gebruikersinterface om (Nederlands, Engels, enzovoort).
- **Themes**: het kleurenthema van het programma.
- **Dagontvangsten**: de instellingen voor het aanmaken van dagontvangsten.

## 3. Basisbestanden voor de boekhouding

In het menu **Parameters** beheert u verder:

- **Algemene rekeningen - standaard**: het standaard rekeningschema dat nieuwe dossiers meekrijgen; met **Algemene rekeningen dossier -&gt; standaard** kopieert u het schema van een dossier naar het standaardschema.
- **Verkoopsvoorwaarden en extra teksten**: de teksten op uw verkoopdocumenten;
- **Betaalwijze** en **Verzendwijze**: de codes die u op documenten en fiches kiest;
- **Teksten rappels**: de teksten voor uw [rappels](../Rappels/README.md);
- **Teksten email**: de e-mailsjablonen (zie [E-mail](../Email/README.md) §2);
- **Rapporten**: de rapportdefinities en -sjablonen.

Daarnaast stelt u per dossier de **dagboeken** en **centralisaties**, de **valuta's en koersen** en de **BTW-codes** in via de basisbestanden van het dossier.

## 4. Import

Het submenu **Import** bevat de [klassieke imports](../Import/README.md): Excel (artikels, klanten, leveranciers), Cubic Dos, Bob 50, Winbooks en Exact.

## 5. Opties

- **Algemene opties**: de hoofdinstellingen van het programma: paden, standaardwaarden, e-mailinstellingen en dergelijke;
- **Scherm opties**: hoe schermen en grids zich gedragen (kolombreedtes, lettergrootte, vensterpositie).

### 5.1 Standaard mappen voor aangiften (Intervat / Belcotax)

Op de tab **Intervat** van de **Algemene opties** stelt u in waar AccoWin de XML-bestanden van uw aangiften bewaart (BTW-aangiften, BTW-listings, IC-, OSS- en IOSS-aangiften). Op de tab **Belcotax** stelt u in waar de Belcotax-opgaven worden bewaard.

Met de knop **Standaard mappen...** op de tab **Intervat** laat u AccoWin deze mappen in één keer aanmaken en invullen:

1. Kies de **hoofdmap** (standaard de map `\_Intervat` onder de AccoWin-map). De Belcotax-opgaven krijgen hun eigen standaardmap `\_XML`.
2. Kies eventueel een **dossiersubmap**: geen, `<VAT>` (BTW-nummer), `<REFERTE>` (dossierreferte) of `<NAME>` (dossiernaam). Zo centraliseert u alle aangiften van een dossier in één eigen submap.
3. AccoWin maakt de vaste submappen aan: `VAT` voor de BTW-aangiftes, en `IC`, `VATLIST`, `OSS` en `IOSS` voor de overige aangiften, plus `FOD` en `EBOX` voor de gedownloade FOD- en eBox-documenten (onder de gekozen dossiersubmap).

De BTW-aangiften komen altijd rechtstreeks in de map `VAT` onder de hoofdmap terecht: één BTW-aangiftebestand bevat immers de aangiften van alle geselecteerde dossiers. Om dezelfde reden worden ook de Belcotax-opgaven rechtstreeks in de Belcotax-map bewaard.

De gekozen dossiersubmap wordt als **variabele** in het pad bewaard, bijvoorbeeld `C:\AccoWin\_Intervat\<VAT>\IC`. Wanneer u een aangifte genereert, vervangt AccoWin de variabele automatisch door de gegevens van het dossier waarvoor u genereert. U stelt dus één keer een bewaarlocatie in die voor alle dossiers werkt.

Op de tab **Intervat** stelt u in de groep *Standaard paden downloaden documenten (FOD / eBox)* ook de **downloadmap voor FOD- en eBox-documenten** in; de knop **Standaard mappen...** vult ze mee in (onder dezelfde dossiersubmap). Deze downloadmap mag eveneens een **variabele** bevatten (bv. `<VAT>`), die AccoWin bij het downloaden vervangt door de gegevens van het huidige dossier; daarna maakt AccoWin per btw-nummer nog automatisch een eigen submap aan (plus een submap `Archived` voor gearchiveerde bestanden).

## 6. Tips

- Controleer bij een nieuwe installatie eerst de **algemene opties** vóór u dossiers maakt: veel standaardwaarden komen daarvandaan.
- Houd het **standaard rekeningschema** actueel: nieuwe dossiers overnemen het ongewijzigd.
- Wijzigingen aan teksten en betaal-/verzendwijzen gelden voor alle dossiers; controleer ze op een testdossier vóór een productiedossier.

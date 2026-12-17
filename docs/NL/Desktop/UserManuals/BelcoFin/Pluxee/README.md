# Desktop - BelcoFin - Pluxee (Maaltijdcheques)

## 1. Inleiding

**BelcoFin** kan maaltijdcheques voor de **bedrijfsleiders** van een aangever bestellen bij **[Pluxee](https://www.pluxeegroup.com)** (vroeger Sodexo). U stelt per aangever in dat er besteld wordt, kiest daarna per aangever en per maand welke bestelling wordt aangemaakt, en **BelcoFin** stuurt het bestellingsbestand **automatisch** door via de **LBRP Cloud** naar Pluxee.

Er is **één bestand per aangever per maand** met daarin alle bedrijfsleiders van die aangever die die maand maaltijdcheques hebben. De bestelling betreft **elektronische maaltijdcheques** (product `MVE`).

Hiervoor is een licentie nodig met de optie **"Connect"** — dat is een **aparte licentie-optie** voor het menu **Connect** — én met de optie **"Export loonboekingen formaat sociaal secretariaat"**; ziet u het menu-item niet, neem dan contact op met uw verdeler.

## 2. Voorwaarden

- De aangever heeft een **ondernemingsnummer** (de aangever is zowel de verzender als de klant in het bestelbestand).
- De bedrijfsleiders op de weddefiches hebben een **rijksregisternummer**, een **adres** en een **taal** (de begunstigde van de cheques).
- U bent **aangemeld bij de LBRP Cloud** (menu **Connect** — BelcoFin gebruikt de opgeslagen cloud-aanmelding automatisch bij het versturen). Zie [Cloud](../Cloud/README.md).
- De toepassing **Pluxee** is geactiveerd voor uw organisatie in de LBRP Cloud en uw cloudgebruiker heeft minstens de rol **Editor** om te versturen.

## 3. Instellingen

### 3.1 Op de fiche van de aangever

Open de aangever en ga naar de tab **Loonboekingen**. Stel **Maaltijdcheques bestellen bij** in op **Pluxee**. Laat de keuze leeg wanneer voor deze aangever geen cheques besteld worden; alleen aangevers met **Pluxee** verschijnen in het bestelscherm.

Controleer het **ondernemingsnummer**, het **adres** en de **taal** van de aangever: die gaan ongewijzigd in het bestand.

### 3.2 Op de weddefiche van de bedrijfsleider

Voor elke bedrijfsleider die maaltijdcheques krijgt, legt u op de weddefiche per maand vast:

- het **aantal maaltijdcheques** (maximum 999 per maand);
- de **zichtwaarde** per cheque (tussen € 1,09 en € 12,00).

De **werkgeversbijdrage** wordt niet in het bestelbestand doorgegeven — zij wordt enkel op de fiche en in de loonberekening gebruikt. Ook het **rijksregisternummer**, het **adres** en de **taal** van de bedrijfsleider moeten ingevuld zijn: BelcoFin gebruikt ze om de begunstigde in het bestand aan te maken (`INSS-` + rijksregisternummer, taal NL/FR/DE/EN).

## 4. Maaltijdcheques bestellen

1. Kies in het menu **Connect → Maaltijdcheques bestellen**. Het selectiescherm opent.
2. U ziet alleen de **actieve aangevers** bij wie **Maaltijdcheques bestellen bij** op **Pluxee** staat. Met het **zoekveld** vindt u snel een aangever terug; op de **kolomkoppen** sorteert u de lijst.
3. Kies het **jaar** (standaard het boekjaar van Finprof) en de **maand** waarvoor u wilt bestellen. Het kwartaal wordt niet gebruikt.
4. Kies onder **Aan te maken xml-bestand** of u een **Definitief** of een **Test**-bestelling aanmaakt (standaard **Test**). Deze keuze komt in de bestandsnaam (`R` = reëel, `T` = test) — Pluxee controleert testbestellingen, maar voert ze niet uit. Stuur de eerste bestellingen zeker als **Test**.
5. Selecteer met de **selecteerknoppen** de aangevers waarvoor u een bestelling wilt aanmaken (enkele regels of alle) en klik op **OK**.

**BelcoFin** maakt vervolgens **per geselecteerde aangever één bestand** aan voor de gekozen maand en **verstuurt alle bestanden automatisch in één keer** naar de LBRP Cloud:

- de voortgang ziet u in het voortgangsvenster;
- de bestanden worden bewaard in de map `_MaaltijdCheques` onder de gegevensmap van BelcoFin;
- in het **rapport** ziet u per aangever of het bestand werd aangemaakt en door de cloud werd aanvaard, met de foutmeldingen indien er iets fout liep (bv. ontbrekend of ongeldig ondernemingsnummer, zichtwaarde buiten de grenzen, fout rijksregisternummer).

## 5. Het bestelbestand

- **Bestandsnaam**: `VO-SO-EEEEEEEEEE-AAAAMMJJ-M-SSSS.XML` waarbij `SO` de aanbiedercode is, `EEEEEEEEEE` het ondernemingsnummer van de aangever, `AAAAMMJJ` de datum van aanmaken, `M` de mode (`R` = reëel, `T` = test) en `SSSS` een uniek volgnummer (per dag).
- **Inhoud**: de aangever als verzender en klant (adres-id `F0001`), per bedrijfsleider met maaltijdcheques die maand één **begunstigde** met één **bestelling**: product `MVE` (elektronische maaltijdcheque), het **aantal** cheques en de **zichtwaarde in eurocent** (bv. `0800` = € 8,00).
- Er is **maximaal één bestelling per werknemer per bestand** nodig (de telling is de som van die maand).

## 6. Versturen en opvolgen

- Het versturen gebeurt volledig automatisch via de LBRP Cloud: de cloud **controleert** het bestand, **bewaart** het en schuift het door naar de map `\in` van de Pluxee-server (`sftp.pluxee.be`). De cloud stuurt niets door zolang er nog testbestellingen worden gedaan: in de **DEV**-omgeving worden de bestanden per e-mail naar de testadressen gestuurd.
- Zodra Pluxee het bestand verwerkt, plaatst het een **antwoordbestand** waarin de bestelling **aanvaard** (ACC) of **geweigerd** (REF) wordt. De opvolging hiervan gebeurt (voorlopig) bij Pluxee zelf; uw contactpersoon bij Pluxee kan u hierover inlichten.
- Technische details over de cloud-verwerking staan in de [Pluxee API-handleiding](../../../../Cloud/DevManuals/Pluxee/README.md) van de LBRP Cloud.

## 7. Tips en beperkingen

- Controleer vóór het bestellen of het **aantal** en de **zichtwaarde** op de weddefiches actueel zijn; de bestelling gebruikt die gegevens ongewijzigd.
- Bestel **tijdig**: houd rekening met de levertijd tussen bestelling en levering bij Pluxee.
- **Nulbestellingen** (een kaart aanvragen of een correctie op de werkgeversbijdrage, `aantal = 0`) worden niet ondersteund door deze flow — uitsluitend normale bestellingen.
- De antwoorden en de levering van de cheques lopen buiten **BelcoFin** om; houd de bestelling zelf bij in uw eigen administratie.
- De aangemaakte bestanden blijven in de map `_MaaltijdCheques` staan; u kunt ze daar opnieuw raadplegen of als back-up bewaren.
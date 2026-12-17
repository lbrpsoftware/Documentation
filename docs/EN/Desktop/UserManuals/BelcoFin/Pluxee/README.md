# Desktop - BelcoFin - Pluxee (Meal vouchers)

## 1. Introduction

**Belcofin** can order meal vouchers (maaltijdcheques) for the **directors** of a declarant at **[Pluxee](https://www.pluxeegroup.com)** (formerly Sodexo). You set per declarant that an order is placed, choose per declarant and per month which order is created, and **Belcofin** sends the order file **automatically** via the **LBRP Cloud** to Pluxee.

There is **one file per declarant per month** containing all directors of that declarant who have meal vouchers that month. The order concerns **electronic meal vouchers** (product `MVE`).

This requires a licence with the option **"Connect"** — a **separate licence option** for the **Connect** menu — and with the option **"Export payroll bookings social secretariat format"**; when you do not see the menu item, contact your reseller.

## 2. Requirements

- The declarant has an **enterprise number** (the declarant is both the sender and the customer in the order file).
- The directors on the wage records have a **national number** (rijksregisternummer), an **address** and a **language** (the beneficiary of the vouchers).
- You are **logged in to the LBRP Cloud** (menu **Connect** — Belcofin uses the stored cloud login automatically when sending). See [Cloud](../Cloud/README.md).
- The **Pluxee** application is enabled for your organization in the LBRP Cloud and your cloud user has at least the **Editor** role to send.

## 3. Settings

### 3.1 On the declarant record

Open the declarant and go to the tab **Loonboekingen** (Payroll bookings). Set **Maaltijdcheques bestellen bij** (Order meal vouchers at) to **Pluxee**. Leave the choice empty when no vouchers are ordered for this declarant; only declarants with **Pluxee** appear in the order screen.

Check the **enterprise number**, the **address** and the **language** of the declarant: they go into the file unchanged.

### 3.2 On the wage record of the director

For every director who receives meal vouchers you record per month on the wage record:

- the **number of meal vouchers** (maximum 999 per month);
- the **face value** per voucher (between € 1.09 and € 12.00).

The **employer contribution** is not passed on in the order file — it is only used on the record and in the payroll calculation. The **national number**, the **address** and the **language** of the director must also be filled in: Belcofin uses them to create the beneficiary in the file (`INSS-` + national number, language NL/FR/DE/EN).

## 4. Ordering meal vouchers

1. Choose **Maaltijdcheques bestellen** (Order meal vouchers) in the **Connect** menu. The selection screen opens.
2. You only see the **active declarants** for which **Maaltijdcheques bestellen bij** is set to **Pluxee**. With the **search box** you quickly find a declarant back; click the **column headers** to sort the list.
3. Choose the **year** (by default the Finprof book year) and the **month** you want to order for. The quarter is not used.
4. Under **Aan te maken xml-bestand** (XML file to create) choose whether you create a **Definitief** (final) or a **Test** order (by default **Test**). This choice ends up in the file name (`R` = real, `T` = test) — Pluxee validates test orders but does not execute them. Send the first orders as **Test** for sure.
5. With the **selection buttons** check the declarants you want to create an order for (single rows or all) and click **OK**.

**Belcofin** then creates **one file per selected declarant** for the chosen month and **sends all files automatically in one go** to the LBRP Cloud:

- you see the progress in the progress window;
- the files are stored in the `_MaaltijdCheques` folder under the Belcofin data folder;
- in the **report** you see per declarant whether the file was created and accepted by the cloud, with the error messages when something went wrong (for example a missing or invalid enterprise number, a face value outside the limits, a wrong national number).

## 5. The order file

- **File name**: `VO-SO-EEEEEEEEEE-AAAAMMJJ-M-SSSS.XML` where `SO` is the issuer code, `EEEEEEEEEE` the enterprise number of the declarant, `AAAAMMJJ` the creation date, `M` the mode (`R` = real, `T` = test) and `SSSS` a unique sequence number (per day).
- **Contents**: the declarant as sender and customer (address id `F0001`), and per director with meal vouchers that month one **beneficiary** with one **order**: product `MVE` (electronic meal voucher), the **number** of vouchers and the **face value in euro cents** (for example `0800` = € 8.00).
- At most **one order per worker per file** is needed (the count is the sum of that month).

## 6. Sending and follow-up

- Sending happens fully automatically via the LBRP Cloud: the cloud **validates** the file, **stores** it and forwards it to the `\in` folder of the Pluxee server (`sftp.pluxee.be`). Nothing is forwarded to Pluxee outside production: in the **DEV** environment the files are mailed to the test addresses.
- As soon as Pluxee processes the file, it places an **answer file** in which the order is **accepted** (ACC) or **refused** (REF). The follow-up of this happens (for now) at Pluxee itself; your contact person at Pluxee can inform you about it.
- Technical details about the cloud processing are in the [Pluxee API manual](../../../../../NL/Cloud/DevManuals/Pluxee/) (Dutch) of the LBRP Cloud.

## 7. Tips and limitations

- Before ordering, check that the **number** and the **face value** on the wage records are current; the order uses those data unchanged.
- Order **in time**: take the lead time between the order and the delivery at Pluxee into account.
- **Zero orders** (requesting a card or a correction on the employer contribution, `number = 0`) are not supported by this flow — only normal orders.
- The answers and the delivery of the vouchers happen outside **Belcofin**; keep track of the order in your own administration.
- The created files stay in the `_MaaltijdCheques` folder; you can consult them there again or keep them as a backup.
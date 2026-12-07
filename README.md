# Rezervacije stolova – Fenix

Javna stranica sa rezervacijama stolova (liga i obične rezervacije).

- Stranica: `index.html`, objavljena preko GitHub Pages.
- Podaci: Google tabela „Fenix – rezervacije stolova“ (tab **Rezervacije**). Stranica je čita
  pri otvaranju i osvežava na svaka 2 minuta. Tabela mora biti deljena kao
  „Anyone with the link – Viewer“.

Kolone u tabeli (stranica ih nalazi po nazivu, redosled nije bitan): **Tip** (Liga / Rezervacija),
**Grupa** (A / B, samo za ligu), **Datum** (npr. 5.12.2026), **Od**, **Do**
(za ligu može prazno, računa se 1,5 sat), **Sto** (1, 2, 3), **Ime / igrači** (javno vidljivo).

Dužina meča (`MATCH`) i rezervno radno vreme (`DEFAULT_HOURS`, ako kartica Stolovi ne može da se učita) su na vrhu skripte u `index.html`.

Za razvoj i ideje za dalje: vidi `CLAUDE.md`.

## Radno vreme stolova (kartica "Stolovi")

| Datum | Sto | Od | Do |
|---|---|---|---|
| *(prazno)* | 1 | 16:00 | 24:00 |
| 05.12.2026 | 3 | 14:00 | 18:00 |

- Red **bez datuma** je redovno vreme stola za svaki dan.
- Red **sa datumom** važi samo taj dan i zamenjuje redovno vreme tog stola.
- Datum sa praznim Od/Do znači da je sto taj dan zatvoren.
- Novi sto se dodaje samo novim brojem u koloni Sto. Sto bez redovnog vremena se prikazuje samo danima kad ima red sa datumom ili rezervaciju.

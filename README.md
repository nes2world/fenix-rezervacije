# Rezervacije stolova – Fenix

Javna stranica sa rezervacijama stolova (liga i obične rezervacije).

- Stranica: `index.html`, objavljena preko GitHub Pages.
- Podaci: Google tabela „Fenix – rezervacije stolova“ (tab **Rezervacije**). Stranica je čita
  pri otvaranju i osvežava na svaka 2 minuta. Tabela mora biti deljena kao
  „Anyone with the link – Viewer“.

Kolone u tabeli (stranica ih nalazi po nazivu, redosled nije bitan): **Tip** (Liga / Rezervacija),
**Grupa** (A / B, samo za ligu), **Datum** (npr. 5.12.2026), **Od**, **Do**
(za ligu može prazno, računa se 1,5 sat), **Sto** (1 ili 2), **Ime / igrači** (javno vidljivo).

Radno vreme stolova i dužina meča su na vrhu skripte u `index.html` (`TABLES`, `MATCH`).

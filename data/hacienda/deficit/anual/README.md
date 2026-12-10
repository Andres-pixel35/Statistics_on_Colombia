# Anual

- `balance_cop.csv.gz` — annual fiscal balance (Gobierno Nacional Central), **miles de millones
  (COP)** — same unit as `data/banco_republica/GDP/nominal_annual.csv.gz`'s `PIB`.
- `balance_pib.csv.gz` — same rows, **% of GDP** (DANE GDP denominator), already in
  percentage-point units (not a 0-1 fraction).
- `preliminary_years.csv.gz` — the year(s) the source marks as not-yet-final (see below).

`Grupo` — the row's ancestor `Concepto` chain (e.g. `Renta`'s Grupo is
`1. INGRESOS TOTALES ... > INGRESOS CORRIENTES DE LA NACION > DIAN`), taken from the
source workbook's own outline indent levels. Empty for top-level rows
(`1. INGRESOS TOTALES`, `2. PAGOS TOTALES`, ...).

Both cover 1994-2025; **2025 figures are preliminary** per the source's `*Cifras
preliminares` footnote (the `*` marker was stripped from the column name and recorded in
`preliminary_years.csv.gz` instead).

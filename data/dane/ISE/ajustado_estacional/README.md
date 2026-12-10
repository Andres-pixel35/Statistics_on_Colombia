# ISE - Datos ajustados por estacionalidad y calendario (Cuadro 2)

Source: DANE, Indicador de Seguimiento a la Economia (ISE), 9-actividades breakdown.

- `indice.csv.gz`: index points, base year 2015 = 100.
- `tasas_mensuales.csv.gz`: month-over-month growth rate (%).
- `tasas_ano_corrido.csv.gz`: cumulative year-to-date growth rate (%).

Columns: `Fecha` (year), `Concepto` (Actividades primarias/secundarias/terciarias, or the
overall ISE total), `Rama` (specific activity, or same as Concepto for group/grand totals),
`Enero`..`Diciembre`.

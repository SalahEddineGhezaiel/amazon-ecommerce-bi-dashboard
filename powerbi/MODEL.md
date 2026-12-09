# Power BI model — Amazon India sales

Source: the star schema exported by the notebook (section D.4) in `data/clean/`.

## Tables and column types

| Table | Key | Columns to type explicitly in Power Query |
|---|---|---|
| `fact_orders` | `source_row_id` | `ship_postal_code` → **Text** (contains "Non renseigné"); `amount`, `unit_price` → Decimal number; `qty`, `date_key`, `geo_key` → Whole number; `b2b`, `has_promotion`, `is_*` → True/False |
| `dim_date` | `date_key` | `date`, `week_start` → Date; `is_weekend`, `is_partial_month` → True/False |
| `dim_product` | `sku` | `size_order` → Whole number |
| `dim_geography` | `geo_key` | — |
| `dim_status` | `status` | `is_revenue`, `is_shipped` → True/False |

## Relationships (all many-to-one, single direction, dimension → fact)

| From (many) | To (one) |
|---|---|
| `fact_orders[date_key]` | `dim_date[date_key]` |
| `fact_orders[sku]` | `dim_product[sku]` |
| `fact_orders[geo_key]` | `dim_geography[geo_key]` |
| `fact_orders[status]` | `dim_status[status]` |

`dim_date` is marked as the date table (column `date`).
Sort-by-column: `month_name` by `month_num`, `day_name` by `day_of_week_num`, `size` by `size_order`.
Data categories: `ship_state` = State or Province, `ship_city` = City, `country` = Country.

## Measures (table `_Mesures`)

The formulas implement the KPI table A.3.2 of the notebook. Expected values with no filter come from `data/clean/kpi_reference.csv`.

| KPI | Measure | DAX | Format | Expected (no filter) |
|---|---|---|---|---|
| K01 | `CA net` | `CALCULATE ( SUM ( fact_orders[amount] ), dim_status[is_revenue] = TRUE () )` | Whole number, thousands separator | 69 660 658 |
| K02 | `Nombre de commandes` | `DISTINCTCOUNT ( fact_orders[order_id] )` | Whole number | 120 378 |
| — | `Commandes avec CA` | `CALCULATE ( DISTINCTCOUNT ( fact_orders[order_id] ), dim_status[is_revenue] = TRUE () )` | Whole number | — |
| K03 | `Panier moyen` | `DIVIDE ( [CA net], [Commandes avec CA] )` | Decimal, 2 decimals | 694,23 |
| — | `Nombre de lignes` | `COUNTROWS ( fact_orders )` | Whole number | 128 969 |
| — | `Lignes annulées` | `CALCULATE ( [Nombre de lignes], dim_status[status_group] = "Annulé" )` | Whole number | — |
| K04 | `Taux d'annulation` | `DIVIDE ( [Lignes annulées], [Nombre de lignes] )` | Percentage, 2 decimals | 14,21 % |
| — | `Lignes expédiées` | `CALCULATE ( [Nombre de lignes], dim_status[is_shipped] = TRUE () )` | Whole number | — |
| — | `Lignes retournées` | `CALCULATE ( [Nombre de lignes], dim_status[status_group] = "Retourné" )` | Whole number | — |
| K05 | `Taux de retour` | `DIVIDE ( [Lignes retournées], [Lignes expédiées] )` | Percentage, 2 decimals | 1,92 % |
| K06 | `Quantité vendue` | `CALCULATE ( SUM ( fact_orders[qty] ), dim_status[is_revenue] = TRUE () )` | Whole number | 107 904 |
| K07 | `Part du CA B2B` | `DIVIDE ( CALCULATE ( [CA net], fact_orders[b2b] = TRUE () ), [CA net] )` | Percentage, 2 decimals | 0,79 % |
| K08 | `Taux de lignes promotionnelles` | `DIVIDE ( CALCULATE ( [Nombre de lignes], fact_orders[has_promotion] = TRUE () ), [Nombre de lignes] )` | Percentage, 2 decimals | 61,89 % |
| K09 | `Part fulfilment Amazon` | `DIVIDE ( CALCULATE ( [Nombre de lignes], fact_orders[fulfilment] = "Amazon" ), [Nombre de lignes] )` | Percentage, 2 decimals | 69,55 % |
| B08 | `Prix unitaire moyen` | `DIVIDE ( [CA net], [Quantité vendue] )` | Decimal, 2 decimals | — |

Notes:
- `SUM` ignores blank amounts: the 229 lines with an unknown amount (`is_amount_missing`) never add invented revenue.
- `DIVIDE` returns blank instead of an error when a filter leaves a zero denominator.
- No implicit measures: numeric columns of the fact table are set to "Don't summarize" and hidden; visuals use only these measures.

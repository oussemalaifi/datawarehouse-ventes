# Sales data warehouse

From an operational sales database to a star schema, to answer one question from the finance team: who are our ten best customers?

![Top 10 customers by revenue](docs/top10-clients.png)

## Result

Three customers stand out, each above €52,000: Suprêmes délices, Frankenversand and Ernst Handel. The fourth is at €39,033.

## Star schema

```
DIM_DATE   DIM_CLIENT   DIM_PRODUIT   DIM_CATEGORIE   DIM_FOURNISSEUR
      \          \           |            /             /
                        FAIT_VENTES
      quantite, prixunit, remise, montant
```

`montant = quantite × prixunit × (1 − remise)`, that is, amount = quantity × unit price × (1 − discount)

## ETL

- **Dimensions**: loaded with Talend Open Studio
- **Fact table**: extracted in SQL, then imported into PostgreSQL as CSV, because the Talend load was blocked by foreign keys and data types
- **Reporting**: a SQL query, then a ggplot2 chart

## Contents

| File | Role |
|---|---|
| `ma_base_STI.sql` | PostgreSQL backup (`pg_restore` format) |
| `talend.project` | Talend project |
| `mcd/` | Conceptual data model |
| `fait_ventes.csv` | Exported fact table |
| `TOP10.R` | Top 10 chart |
| `docs/rapport.pdf` | Full report, in French |

**Stack**: PostgreSQL, SQL, Talend, R, ggplot2

Built with Amin Amri, BUT Data Science degree, IUT Clermont Auvergne, Aurillac.

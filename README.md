# Datawarehouse des ventes

D'une base de gestion commerciale à un modèle en étoile, pour répondre à une question du service Finances : qui sont nos dix meilleurs clients ?

![Top 10 des clients par chiffre d'affaires](docs/top10-clients.png)

## Résultat

Trois clients se détachent, chacun au-dessus de 52 000 € : Suprêmes délices, Frankenversand et Ernst Handel. Le quatrième est à 39 033 €.

## Modèle en étoile

```
DIM_DATE   DIM_CLIENT   DIM_PRODUIT   DIM_CATEGORIE   DIM_FOURNISSEUR
      \          \           |            /             /
                        FAIT_VENTES
      quantite, prixunit, remise, montant
```

`montant = quantite × prixunit × (1 − remise)`

## Chaîne ETL

- **Dimensions** : chargées avec Talend Open Studio
- **Table de faits** : extraite en SQL, puis importée en CSV dans PostgreSQL. Le chargement par Talend bloquait sur les clés étrangères et les types
- **Restitution** : requête SQL, puis graphique ggplot2

## Contenu

| Fichier | Rôle |
|---|---|
| `ma_base_STI.sql` | Sauvegarde PostgreSQL (format `pg_restore`) |
| `talend.project` | Projet Talend |
| `mcd/` | Modèle conceptuel de données |
| `fait_ventes.csv` | Table de faits exportée |
| `TOP10.R` | Graphique du top 10 |
| `docs/rapport.pdf` | Rapport complet |

**Stack** : PostgreSQL, SQL, Talend, R, ggplot2

Projet réalisé avec Amin Amri, BUT Sciences des Données, IUT Clermont Auvergne, site d'Aurillac.

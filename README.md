# SQL Mastery & Beyond: From Fundamentals to Data Engineering

Bienvenue dans ce dépôt de référence dédié à la maîtrise du langage **SQL** et de tout son écosystème. 

Ce repository a été conçu à la fois comme un **carnet de bord d'apprentissage personnel**, une **banque de requêtes réutilisables** et un **guide pratique** illustrant l'application du SQL dans les domaines de la **Data Analytics**, du **Data Engineering** et du **développement logiciel**.

---

### Objectifs du Dépôt

* **Avoir une base solide :** Comprendre les fondements théoriques et pratiques du SQL (Jointures, Aggrégations, Sous-requêtes, Window Functions).
* **Appliquer au Business (Data Analytics) :** Résoudre des cas d'usage réels (Analyse de cohorte, Rétention, Churn, Funnel de conversion).
* **Penser Architecture & Échelle (Data Engineering) :** Maîtriser la modélisation de données (Schémas en étoile/flocon), l'optimisation de requêtes, le suivi de performance (Plans d'exécution, Index) et la transformation avec **dbt**.
* **Manipuler le SQL dans le Code :** Passer du SQL pur à son exécution applicative à l'aide de connecteurs bas niveau, de query builders et d'ORMs (**SQLAlchemy Core & ORM**, **Psycopg**, **DuckDB**, **Polars/Pandas**).

---

### Philosophie de Conception

1. **Reproductibilité :** La majorité des exemples s'appuient sur des bases légères embarquées (SQLite / DuckDB) ou des scripts DDL d'initialisation pour être exécutés immédiatement.
2. **Qualité & Lisibilité :** Chaque script `.sql` ou `.py` est abondamment commenté, expliquant non seulement le *comment*, mais aussi le *pourquoi* et la logique métier associée.
3. **Approche Multi-moteurs :** Une section dédiée met en avant les nuances entre les principaux dialectes modernes (**PostgreSQL**, **DuckDB**, **Snowflake**, **BigQuery**).


## 📁 Structure du Dépôt

```text
sql-mastery-hub/
├── README.md
├── LICENSE
├── .gitignore
│
├── 01-fundamentals/                     # Les bases essentielles du SQL
│   ├── README.md
│   ├── 01-basic-queries/
│   │   ├── select_where_filter.sql
│   │   └── exercices.md
│   ├── 02-aggregations/
│   │   └── group_by_having.sql
│   └── 03-joins/
│       └── inner_left_right_joins.sql
│
├── 02-intermediate-advanced/            # Concept avancés & optimisation
│   ├── README.md
│   ├── window-functions/
│   │   ├── ranking_row_number_rank.sql
│   │   └── lead_lag_running_totals.sql
│   ├── subqueries-and-ctes/
│   │   ├── recursive_ctes.sql
│   │   └── subqueries_vs_joins.sql
│   └── optimization-indexes/
│       ├── indexes_and_execution_plans.sql
│       └── query_tuning_tips.md
│
├── 03-sql-for-data-analytics/          # Cas d'usage Business & Métriques
│   ├── README.md
│   ├── cohort-analysis/
│   │   └── retention_rates.sql
│   ├── funnel-analysis/
│   │   └── conversion_funnel.sql
│   └── business-metrics/
│       └── mrr_churn_ltv.sql
│
├── 04-sql-for-data-engineering/        # Architecture, Modélisation & Transformations
│   ├── README.md
│   ├── data-modeling/
│   │   ├── star_schema_vs_snowflake.sql
│   │   └── ddl_schemas.sql
│   ├── dbt-transformations/
│   │   └── models/
│   └── etl-elt-patterns/
│       ├── upsert_merge_statements.sql
│       └── partitioning_sharding.md
│
├── 05-sql-in-code/                      # Intégration du SQL dans la programmation
│   ├── README.md
│   ├── requirements.txt
│   ├── python-sqlalchemy/
│   │   ├── 01-core-raw-sql/             # Executer du Raw SQL de manière sécurisée
│   │   │   └── execute_raw_queries.py
│   │   ├── 02-core-expression-language/ # Query builder programmatique
│   │   │   └── query_builder_core.py
│   │   └── 03-orm-declarative/          # Approche ORM orientée objet (Models & Sessions)
│   │       ├── models.py
│   │       ├── crud_operations.py
│   │       └── relationships_joins.py
│   ├── python-db-drivers/               # Drivers bas niveau (Psycopg3, DuckDB)
│   │   ├── psycopg3_postgres.py
│   │   └── duckdb_python.py
│   └── data-processing/                 # Intégration avec les librairies Data
│       ├── pandas_sql_integration.py
│       └── polars_sql_context.py
│
├── 06-dialects-and-engines/            # Spécificités des moteurs et moteurs analytiques
│   ├── postgresql/
│   ├── duckdb/
│   ├── snowflake/
│   └── bigquery/
│
├── 07-projects/                         # Projets complets et cas pratiques de A à Z
│   ├── e-commerce-cohorts/
│   │   ├── schema.sql
│   │   ├── dataset_sample.csv
│   │   ├── queries/
│   │   └── README.md
│   └── etl-pipeline-sqlalchemy-duckdb/
│       └── ...
│
└── resources/                           # Aide-mémoires et ressources d'entraînement
    ├── cheatsheets/
    │   └── sql_syntax_cheatsheet.md
    └── interview-prep/
        └── leetcode_and_stratascratch.md
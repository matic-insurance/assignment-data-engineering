Welcome to Matic Data Test assignment

### Setting up environment

#### Option 1: PostgreSQL (recommended)
- [Install dbt](https://docs.getdbt.com/docs/installation)
- [Install postgres](https://www.postgresql.org/download/)
- Create database and user for project
```postgresql
create database data_test_assignment;
create user data_test_assignment with encrypted password 'ThisShouldBeStrongPassword';
grant all privileges on database data_test_assignment to data_test_assignment;
```
- Create DBT profile `~/.dbt/profiles.yml`
```yaml
matic:
  target: dev
  outputs:
    dev:
      type: postgres
      host: localhost
      port: 5432
      user: data_test_assignment
      pass: ThisShouldBeStrongPassword
      dbname: data_test_assignment
      schema: development
      threads: 4
```
- Check configuration. Run `dbt debug` and fix any errors.
- Seed database with data. Run: `dbt seed`

#### Option 2: DuckDB (lightweight, no server required)
If you are unable to set up a PostgreSQL instance, you can use [DuckDB](https://duckdb.org/) as a local alternative. DuckDB is an embedded database that requires no server installation — it stores data in a single file.

1. Install dbt with the DuckDB adapter:
```bash
pip install dbt-duckdb
```
2. Create DBT profile `~/.dbt/profiles.yml`
```yaml
matic:
  target: dev
  outputs:
    dev:
      type: duckdb
      path: data_test_assignment.duckdb
      schema: development
      threads: 4
```
3. Check configuration: `dbt debug`
4. Load seed data (CSV files from the `data/` directory): `dbt seed`

> **Note:** All CSV files in the `data/` directory (`assets.csv`, `carriers.csv`, `home_details.csv`, `leads.csv`, `opportunity_assets.csv`, `policies.csv`) will be loaded as tables via `dbt seed` regardless of which database backend you choose.

### Using the project

Try running the following commands:
- `dbt run`
- `dbt test`


### Resources:
- Learn more about dbt [in the docs](https://docs.getdbt.com/docs/overview)
- Check out [Discourse](https://discourse.getdbt.com/) for commonly asked questions and answers

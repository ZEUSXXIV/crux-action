# Crux migration check

A GitHub Action that checks a pull request's SQL Server migrations **by running them**, before they are merged.

On every pull request it:

1. starts a throwaway SQL Server in a container on the runner,
2. builds a database there from the migrations on the branch the pull request will merge into,
3. runs the pull request's new migration scripts in it, then rolls them back,
4. comments on the pull request with what happened, and marks the check failed when something would break.

It reports:

- **Errors SQL Server gives**, on the script's own line: a column that does not exist, a NOT NULL column added to a table that has rows, a typo.
- **Code the change breaks**: every view, procedure, function and trigger that no longer compiles after it. On the open-source Bitwarden server, renaming one column broke 31 objects; reading the script alone finds 6.
- **What reading the scripts finds**: a column dropped or renamed while code still uses it, an edit to a migration that has already run, scripts out of order, a view that selects `*` from a changed table, a column narrowed.
- **The schema before and after**, as a diff.

Findings also appear beside the lines of the pull request's diff, and in the run's summary.

On **Azure Repos**, the same check runs in Azure Pipelines: see [azure-pipelines](azure-pipelines/README.md).

It is built on [Crux](https://github.com/ZEUSXXIV/crux-downloads), which explains why every table and column in a database exists, from its migrations, commits and pull requests.

## Use it

Add `.github/workflows/crux.yml` to your repository:

```yaml
name: Crux
on: pull_request

permissions:
  contents: read
  pull-requests: write   # to comment on the pull request
  checks: write          # for the separate checks the action adds (see Separate checks)

jobs:
  migrations:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
        with:
          fetch-depth: 0     # the check reads both sides from git, back to where the branch started
      - uses: ZEUSXXIV/crux-action@v1
        with:
          license: ${{ secrets.CRUX_LICENSE }}   # needed from 1 January 2027 (see Serial key)
```

To stop a breaking migration from being merged, make the **Crux / migrations** check required in the branch's protection rules.

### Serial key

**From 1 January 2027 Crux needs a serial key**, and the check fails without one. From 2 December 2026 a run without a
key shows a warning. Add the key before then:

1. In the repository, open **Settings**, **Secrets and variables**, **Actions**, and add a repository secret named
   `CRUX_LICENSE` with the key. An organization secret works too.
2. Pass it to Crux:

   | You use | Add |
   |---|---|
   | The action, or the [drift check](#a-nightly-drift-check) | `license: ${{ secrets.CRUX_LICENSE }}` under `with:` |
   | The reusable workflow | `CRUX_LICENSE: ${{ secrets.CRUX_LICENSE }}` under `secrets:` (see [Separate checks](#separate-checks)) |
   | A `crux` command in a step of your own | `CRUX_LICENSE: ${{ secrets.CRUX_LICENSE }}` under `env:` |

Without `license`, the action uses a `CRUX_LICENSE` environment variable if the step, the job or the runner has one. The
reusable workflow cannot see your workflow's `env`, so it needs the secret.

GitHub does not give secrets to pull requests from **forks**, and gives **Dependabot's** only the secrets added under
**Secrets and variables**, **Dependabot**. So from 1 January 2027 the check fails on a fork's pull request, unless it is
a private repository whose Actions settings send secrets to fork pull requests. For Dependabot, add the key there as well.

### Separate checks

To see each part as a check of its own, use Crux's reusable workflow instead of the action. One job does the work
(one SQL Server, one sandbox) and shows as **migrations**. SQL Readiness, the database tests and the rehearsal each get
a small job after it, which only reads its result and passes or fails, without checking out code or starting a server:

```yaml
name: Crux
on: pull_request

permissions:
  contents: read
  pull-requests: write   # to comment on the pull request

jobs:
  crux:
    uses: ZEUSXXIV/crux-action/.github/workflows/check.yml@v1
    with:
      migrations: db/migrations   # and any of the inputs below
    secrets:
      CRUX_LICENSE: ${{ secrets.CRUX_LICENSE }}         # Crux's serial key, needed from 1 January 2027
      CRUX_PRODUCTION: ${{ secrets.CRUX_PRODUCTION }}   # only to use it as the production connection
```

A secret you have not added is passed as empty, which is fine. `secrets: inherit` passes them all, but GitHub allows it
only within one organization or enterprise, so name them as above.

The pull request then gets:

- **crux / migrations**: what reading the scripts and running them in the sandbox found;
- **crux / SQL Readiness**: when readiness is on;
- **crux / database tests**: when there are tests;
- **crux / rehearsal**: when the new scripts were rehearsed on rows like production's.

Each passes or fails on its own, with its part of the report on its page, so branch protection can require some (say
the migrations and tests) and leave others advisory (readiness). A part that only warns passes, with the warning shown
on it. A part that did not run gets no check. The small jobs take a few seconds each and run side by side, so a pull
request waits about 15 to 30 seconds longer. In a private repository GitHub bills each job as at least a minute, so that
is up to 3 more minutes a run. Their runner can be changed with `report-runs-on`. The comment on the pull request still
holds the whole report.

With the action on its own (above), the same parts are added through GitHub's checks API instead, as **Crux ·
migrations**, **Crux · SQL Readiness** and so on, at no extra cost. That needs `checks: write`. GitHub lists them on the
pull request, but files them under the first workflow run of the commit, so they can be hard to find. `separate-checks:
false` turns them off.

## SQL Readiness

The comment also says what the pull request does to **SQL Readiness**: how ready the schema is for a model to write SQL
against it (relationships declared, clear names, descriptions, sensible types). Crux scores the sandbox before and after
the pull request's scripts and reports:

- the score before and after, such as **84 → 81 (−3)**;
- each finding the change adds, with its fix, also marked beside the script line that names the column;
- the findings it resolves.

It measures the change, not the whole database, so an old schema doesn't fail every pull request. By default it only
reports. To fail the check, set one or more gates:

```yaml
      - uses: ZEUSXXIV/crux-action@v1
        with:
          readiness-fail-on-new: major   # a new finding at major or worse fails the check
          readiness-max-drop: 2          # the score may not fall by more than 2 points
          readiness-min-score: 70        # the score after the change may not be below 70
```

The sandbox has the schema but no rows, so checks that need data (junk values, coded values, big tables with no index)
are left out here. For those, scan a real database on a schedule, with the connection in a secret, usually on a
self-hosted runner that can reach it:

```yaml
on:
  schedule: [{ cron: "0 3 * * 1" }]   # Mondays at 03:00
jobs:
  readiness:
    runs-on: [self-hosted]
    steps:
      - run: crux readiness --sampling --min-score 70 --out readiness.html --summary "$GITHUB_STEP_SUMMARY"
        env:
          CRUX_CONNECTION: ${{ secrets.STAGING_DATABASE }}
          CRUX_LICENSE: ${{ secrets.CRUX_LICENSE }}
```

## Seed data and database tests

The sandbox starts empty, so a script that only fails on real rows (converting a text column that holds `'N/A'` to `INT`, a unique index over duplicates) passes. Two folders beside your migrations change that. Both need Crux 0.6.0 or later.

**Seed data**: `db/seed/*.sql` (or `seeds`, `test-data`), run in name order after the base branch's migrations. Hand-written, representative rows; never a copy of production.

```sql
-- db/seed/01_customers.sql
INSERT INTO dbo.Customers (Id, Name, Phone) VALUES (1, 'Ada', '555-0100'), (2, 'Grace', 'N/A');
```

**Database tests**: `db/tests/*.sql`. Each file is a test that passes when it returns no rows and raises no error. It runs in a transaction that is always rolled back, on the base branch and again after the change, so the check fails only on tests this change breaks, and on new tests that fail.

```sql
-- db/tests/no_negative_totals.sql
SELECT Id, Total FROM dbo.Orders WHERE Total < 0;
```

```sql
-- db/tests/open_orders_view.sql: every open order shows in the view, and nothing else does
SELECT o.Id FROM dbo.Orders o WHERE o.Status = 'open' AND NOT EXISTS (SELECT 1 FROM dbo.OpenOrders v WHERE v.Id = o.Id)
UNION ALL
SELECT v.Id FROM dbo.OpenOrders v JOIN dbo.Orders o ON o.Id = v.Id WHERE o.Status <> 'open';
```

**tSQLt**: test classes (files that call `tSQLt.NewTestClass`) in the tests folder are run by tSQLt, by name, in the same before-and-after comparison. If the repository carries tSQLt's `tSQLt.class.sql` (in a `tSQLt` folder beside the migrations, or in the tests folder), that copy is used; otherwise the action downloads the release `tsqlt-version` names from tsqlt.org and checks its SHA-256 first.

The comment gets a **Database tests** section with each failing test and what it found: the first rows it returned, or its error and line. `tests-fail-on: any` also fails on tests that were already failing; `never` only reports.

To run the same tests on your own machine before pushing, `crux test --sandbox "<a SQL Server sign-in that may create databases>"`.

## Production: what the change does there

The check can also know production, without CI being given a way in. Take a **production snapshot** where production can be reached, with a login that may only read metadata, and commit it at the top of the repository:

```bash
crux snapshot --connection "Server=prod-sql;Database=Shop;User Id=crux_reader;Password=…" --out crux-production.json
```

It holds the structure, each table's rows and size, how often each index, table and column was read (from the index usage statistics and Query Store), and the quietest hours of the busiest tables. Never a row, never a query's text, never who ran a migration. The action finds `crux-production.json` by itself (or set `production`). With it, the check:

- **warns when the change drops or renames what production still uses**: an index it read 3,400 times since the 2nd, a column applications still read;
- **sizes each costly statement** against the table's rows, the server's edition and its quietest hours;
- **rehearses each new script on made-up rows shaped like production's**, in a database of its own on the throwaway server: up to `rehearse-rows` rows a table (200,000 by default), a tenth first and then all of them, while reading and writing the same tables beside it. It finds scripts that fail only once there are rows (a unique index over duplicates, a foreign key over orphans), and how long a script blocks reads and writes, scaled up to production's size. These are warnings: the rows are made up, and a runner is slower than production.

Rather read production directly? Pass `production-connection: ${{ secrets.CRUX_PRODUCTION }}` with a metadata-only login instead.

## A nightly drift check

`ZEUSXXIV/crux-action/drift@v1` compares production with the migrations on a schedule, and keeps one issue open while something was changed there by hand, updating it each night and closing it once production matches again:

```yaml
name: Crux drift check
on:
  schedule:
    - cron: '17 3 * * *'
  workflow_dispatch:
permissions:
  contents: read
  issues: write
jobs:
  drift:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - uses: ZEUSXXIV/crux-action/drift@v1
        with:
          connection: ${{ secrets.CRUX_PRODUCTION }}
          snapshot: true   # also keep a fresh crux-production.json as the run's artifact, to commit
          license: ${{ secrets.CRUX_LICENSE }}   # Crux's serial key, needed from 1 January 2027
```

Without a connection it compares the committed snapshot. Inputs: `connection`, `production`, `migrations`, `issue` (default `true`), `issue-labels`, `fail` (also fail the job, default `false`), `snapshot`, `version`, `license`. Outputs: `drifted` and `issue`. It needs Crux 0.11.0.

## Inputs

| Input | Default | |
|---|---|---|
| `migrations` | found automatically | The migrations folder, relative to the repository. Several can be separated with semicolons. |
| `base` | the pull request's base branch | The branch or commit to compare with. On a push, the previous commit. |
| `fail-on` | `error` | Fail the check on `error`, `warning`, or `never`. |
| `comment` | `true` | Comment on the pull request, updating the same comment on each push. |
| `sandbox` | `true` | Run the new scripts in a throwaway SQL Server. `false` only reads them. |
| `readiness` | `true` | Also report what the change does to SQL Readiness (how ready the schema is for text-to-SQL): the score before and after, and the findings it adds and resolves. |
| `readiness-fail-on-new` | `never` | Fail on a new readiness finding at `critical`, `major` or `minor` or worse. |
| `readiness-max-drop` | (off) | Fail when the readiness score falls by more than this many points. |
| `readiness-min-score` | (off) | Fail when the readiness score after the change is below this. |
| `seed` | found automatically | The seed data folder; `none` for none. |
| `tests` | found automatically | The database tests folder; `none` for none. |
| `tests-fail-on` | `new` | Fail on `new` failing tests (ones the change breaks, and new ones), `any` failing test, or `never`. |
| `tsqlt-version` | `1.0.8083.3529` | The tSQLt release to download when tests use tSQLt and the repository has no copy; `none` never downloads it. |
| `production` | `crux-production.json` if there is one | A production snapshot made by `crux snapshot`; `none` for none. Needs Crux 0.11.0. |
| `production-connection` | (empty) | Instead of a snapshot, production's connection string from a secret, with a metadata-only login. |
| `compare` | `auto` | Preview. Run the views and read-only procedures the change reaches before it and after it, on the same rows in the sandbox (your seed data, or rows Crux makes up), and warn where one the change does not edit gives different results. `off` turns it off. Never an error. SQL Server only; a Crux without it runs the check without it. |
| `rehearse` | `auto` | Rehearse the new scripts on rows like production's: `auto` when its sizes are known, `true`, or `false`. Needs Crux 0.11.0. |
| `rehearse-rows` | `200000` | The most made-up rows in one table for the rehearsal. |
| `app-code` | `false` | Preview. Also read the repository's C# for calls the change breaks: a procedure it drops or renames, a parameter it removes or now needs, and SQL naming a dropped table or column. Each is an error at the C# line. SQL Server only; needs Crux 0.15.0. |
| `separate-checks` | `true` | Also show the migrations, SQL Readiness, the database tests and the rehearsal as separate checks, through the checks API. Needs `checks: write`. The reusable workflow sets it to `jobs`. |
| `version` | `latest` | The Crux version to use, such as `0.5.7`. SQL Readiness needs 0.5.7 or later; seed data and tests need 0.6.0; production snapshots and rehearsals need 0.11.0. |
| `sql-server-image` | `mcr.microsoft.com/mssql/server:2022-latest` | The SQL Server container. |
| `license` | the `CRUX_LICENSE` environment variable, if set | Crux's [serial key](#serial-key), from a secret. Needed from 1 January 2027. |

It needs a Linux runner (`ubuntu-latest`), since SQL Server runs in a Linux container.

## What it reads and writes

- Everything happens on your runner. Your code and scripts are not sent anywhere else, and no model or AI service is used.
- Your application's C# is read only with `app-code: true`, as syntax: nothing is built or run. The comment then names C# files and lines.
- The SQL Server is created for the job, with a random password, and removed at its end. Your own databases are never touched.
- Crux runs the scripts as a database user that SQL Server keeps inside the throwaway database, refuses scripts that try to reach outside it, and rolls every run back.
- The only download besides Crux is tSQLt's release, and only when your tests use tSQLt and the repository has no copy of it; it is checked against a pinned SHA-256.
- The only thing written to GitHub is the comment (and the separate checks), with the token the job already has. The drift check writes one issue.
- Production is never connected to unless you pass `production-connection`; then Crux only reads the catalog, usage statistics, Query Store and the migration history table. The rehearsal's rows are made up, on the throwaway server.
- The serial key is given to Crux as an environment variable and never printed. Crux checks it on the runner, without sending it anywhere.

Pull requests from forks get a read-only token, so they get no comment; the report is still in the run's summary, and the check still passes or fails. From 1 January 2027 it fails for them without a [serial key](#serial-key), which GitHub does not give to forks.

## Supported

SQL Server migrations in the common layouts: Flyway (`V1__name.sql`, with placeholders), DbUp and other numbered or dated scripts. PostgreSQL migrations are read and checked, but not yet run.

## License

The files in this repository are under the MIT license. Crux itself, which the action downloads from its releases, is
proprietary and free to use until the end of 2026; from 1 January 2027 it needs a [serial key](#serial-key). It is under the [Crux End-User Licence Agreement](https://github.com/ZEUSXXIV/crux-downloads/blob/main/EULA.md).

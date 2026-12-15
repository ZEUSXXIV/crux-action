# Crux migration check for Azure Pipelines

The same check as the GitHub Action in this repository, for pull requests in **Azure Repos**: it runs a pull request's
SQL Server migrations in a throwaway database on the agent and comments on the pull request with what they break,
before they are merged.

On each pull request it:

1. starts a throwaway SQL Server in a container on the agent,
2. builds a database there from the migrations on the branch the pull request goes into,
3. runs the pull request's new migration scripts in it, then rolls them back,
4. comments on the pull request with what happened, updating the same comment on each push, and sets a status that a
   branch policy can require.

Findings also appear on the run as warnings and errors at their file and line, and the report is a **Crux** tab of the
run's summary.

## Use it

1. **Add the template to your repository.** Copy [`crux-check.yml`](crux-check.yml) into it, for example as
   `azure-pipelines/crux-check.yml`. (Azure Pipelines can also use a template straight from GitHub, through a
   `resources.repositories` entry, but that needs a GitHub service connection.)

2. **Add a pipeline** that uses it, such as `azure-pipelines.yml`, and create the pipeline from it in Azure DevOps
   (Pipelines, New pipeline, Azure Repos Git, Existing Azure Pipelines YAML file):

   ```yaml
   trigger: none

   pool:
     vmImage: ubuntu-latest

   steps:
     - template: azure-pipelines/crux-check.yml
       parameters:
         migrations: db/migrations
   ```

   It needs a Linux agent with Docker, such as Microsoft's `ubuntu-latest`. The template checks out the repository with
   its whole history; set `checkout: false` if the pipeline checks it out itself, with `fetchDepth: 0`.

3. **Let the pipeline comment.** In Project settings, Repositories, your repository, Security, give the project's build
   service (*Project name* Build Service) **Contribute to pull requests**. Without it the check still runs and fails
   or passes, but warns that it could not comment.

4. **Run it on pull requests.** In Project settings, Repositories, your repository, Policies, the target branch (such as
   `main`): add a **Build validation** policy with this pipeline. To make merging wait for it, set the policy to
   Required, or add a **Status check** policy for `crux/migrations`.

## Serial key

**From 1 January 2027 Crux needs a serial key**, and the check fails without one. From 2 December 2026 a run without a
key shows a warning. Add the key before then:

1. Open the pipeline in Azure DevOps and choose **Edit**, then **Variables**, then **New variable**.
2. Name it `CRUX_LICENSE`, paste the key, and tick **Keep this value secret**.

Nothing changes in your YAML: the template passes the variable to Crux. A variable group works too, if the pipeline uses
it (`variables: [group: your-group]`). On a self-hosted agent, a `CRUX_LICENSE` environment variable set on the machine is
used when the pipeline has no variable of that name.

If you copied `crux-check.yml` into your repository before it read `CRUX_LICENSE`, **copy it again**: an older copy does not
pass the key on.

## Parameters

| Parameter | Default | What it does |
|---|---|---|
| `migrations` | found automatically | The migrations folder. Several can be separated with semicolons. |
| `base` | the pull request's target branch | The branch or commit the change is compared with. |
| `failOn` | `error` | Fail the run on `error`, `warning`, or `never`. |
| `comment` | `true` | Comment on the pull request and set its statuses. |
| `sandbox` | `true` | Run the new scripts in a throwaway SQL Server. `false` for a read-only check. |
| `readiness` | `true` | Measure what the change does to SQL Readiness. |
| `readinessFailOnNew` | `never` | Fail on a new SQL Readiness finding at `critical`, `major` or `minor` or worse. |
| `readinessMaxDrop` | none | Fail when the SQL Readiness score falls by more than this. |
| `readinessMinScore` | none | Fail when the score after the change is below this. |
| `seed` | found automatically | A folder of seed data loaded into the sandbox; `none` for none. |
| `tests` | found automatically | A folder of database tests; `none` for none. |
| `testsFailOn` | `new` | Fail on `new` failing tests, `any`, or `never`. |
| `tsqltVersion` | `1.0.8083.3529` | The tSQLt release to install when tests use tSQLt and the repository has none. |
| `production` | `crux-production.json` if there | A production snapshot made by `crux snapshot`; `none` for none. |
| `compare` | `auto` | Preview. Run the views and read-only procedures the change reaches before it and after it, and warn where one the change does not edit gives different results. `off` turns it off. Never an error. |
| `rehearse` | `auto` | Rehearse new scripts on made-up rows shaped like production's. |
| `rehearseRows` | `200000` | The most made-up rows in one table for the rehearsal. |
| `appCode` | `false` | Preview. Also read the repository's C# for calls the change breaks, each an error at its C# line. SQL Server only; needs Crux 0.15.0. |
| `version` | `latest` | The Crux version to download. Needs 0.13.0 or later. |
| `sqlServerImage` | `mcr.microsoft.com/mssql/server:2022-latest` | The SQL Server container. |
| `checkout` | `true` | Check out the repository with its whole history first. |

## What it reads and writes

- Everything happens on your agent. Your code and scripts are not sent anywhere else, and no model or AI service is
  used.
- Your application's C# is read only with `appCode: true`, as syntax: nothing is built or run.
- The SQL Server is created for the job, with a random password that is hidden from the log, and removed at its end.
- The only things written to Azure DevOps are the comment and the statuses, with the job's own token.
- The serial key is given to Crux as an environment variable and never printed. Crux checks it on the agent, without
  sending it anywhere.

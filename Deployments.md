## What starts a deploy

| Event | Environment | Workflow job |
|---|---|---|
| Push to `main` | `dev` | Development |
| Pull request opened or updated | `pr-<number>` | Preview |
| Pull request closed | `pr-<number>` is removed | Remove the preview |
| Actions, Deploy, Run workflow | the one you choose | Chosen environment |

Production is deployed by hand, and only from `main`: starting the workflow for `prod` from another branch does nothing.

The steps of a deploy are listed in [[How it works]].

## Reading a run

The deploy job prints one line per step:

```
==> Uploading release 20261222-093144-4debe78 for "prod"
==> Checking the environment on the host
==> Deploying on the host
==> Deploying release 20261222-093144-4debe78 to "prod" (https://example.com)
==> Saving a database snapshot before the deploy
==> Switching the live release
==> Running database updates and importing configuration (drush deploy)
==> Checking that the site answers
==> Release 20261222-093144-4debe78 is live on https://example.com
```

Lines that start with `|` are the output of Drush.

The logs of a public repository are public. The workflows are written so that no secret is printed, and the Operations workflow offers no way to run an arbitrary command. Keep it that way in your own additions: never print a one-time login link or a database dump in a workflow.

## When a deploy fails

Before the switch, nothing has changed for visitors. The new release is removed and the run fails.

After the switch, for example when `drush deploy` or the check of the site fails, the deploy undoes itself:

```
The deploy failed: Smoke test failed. https://example.com/?active-drupal-check=f84e4cf answered
with HTTP 200 but the page does not contain "Welcome".
==> Rolling back to release 20261222-091934-dc17e2e
==> Restoring the database snapshot taken before the deploy
Rolled back: "prod" is serving release 20261222-091934-dc17e2e again.
```

The run fails, so GitHub notifies whoever started it. Fix the cause and deploy again.

## Rolling back by hand

Use the **Operations** workflow.

| Operation | What it does |
|---|---|
| `rollback` | Switches to the release that was live before the current one. The database is left as it is. |
| `rollback` with a release id as the argument | Switches to that release. |
| `rollback-with-database` | Also restores the database snapshot taken before the current release was deployed. Everything written to the database since then is lost. Needs the name of the environment in the confirmation field. |

Choose `rollback` when the new code is wrong but its database updates are compatible with the old code. Choose `rollback-with-database` when the deploy changed the database in a way the old code cannot work with.

How far back you can go is set by `deploy.keep_releases` and `backup.keep_predeploy`.

A rollback is not recorded in Git. The next deploy puts the newest commit live again, so revert or fix the commit that caused the trouble.

## Approvals for production

The reusable deploy workflow takes an optional `github-environment` input. Name a GitHub environment there, and give that environment required reviewers in the repository settings: production deploys then wait for an approval.

```yaml
  manual:
    uses: radimklaska/active-drupal/.github/workflows/deploy.yml@main
    with:
      environment: ${{ inputs.environment }}
      github-environment: ${{ inputs.environment == 'prod' && 'production' || '' }}
```

## Building

The build job runs `composer install --no-dev --optimize-autoloader` with the PHP version given as `php-version`. Use the version of the host, so that Composer checks the platform requirements against it.

Front-end assets that need a build step are not built by the reusable workflow. Commit the built files, or build them in a Composer script.

## One deploy at a time

Deploys to one environment queue up on GitHub, and the host holds a lock per environment while one runs. Deploys to different environments can run at the same time.

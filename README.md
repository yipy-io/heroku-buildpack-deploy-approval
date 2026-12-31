# heroku-buildpack-deploy-approval

Rejects a push to Heroku unless a GitHub workflow approved the commit first, so that a deploy can't skip the workflow's checks.

Our deploy workflows set a commit status, `deploy/staging` or `deploy/production`, right before they push to Heroku. During the build, this buildpack asks GitHub for that status. The build fails unless the latest one:

- is `success`
- was set by `github-actions[bot]`
- is less than an hour old

A failed build rejects the push, and the app keeps running what it had. Rollbacks and config var changes don't build, so they're never blocked.

It's a buildpack, rather than part of each app, so that a commit can't remove the check that it has to pass.

## Setup

The buildpack reads GitHub as a GitHub App, which belongs to the organization instead of a person and has no token to renew. One App covers every repository. It needs one permission, read-only access to commit statuses, and no webhook. Install it on the app's repository.

Set these config vars on the app:

| Config var                       | Value                                                                                       |
|----------------------------------|---------------------------------------------------------------------------------------------|
| `DEPLOY_APPROVAL_GITHUB_APP_ID`  | The App ID, from the GitHub App's settings page                                             |
| `DEPLOY_APPROVAL_GITHUB_APP_KEY` | The App's private key: the whole `.pem` file, with its line breaks                          |
| `DEPLOY_APPROVAL_REPOSITORY`     | The app's GitHub repository, e.g. `yipy-io/yipy2`                                           |
| `DEPLOY_APPROVAL_REQUIRED`       | `staging` or `production`: the environment to check for. The check is off when it's not set |

Then add the buildpack in first place, so that a push is rejected before anything is built: `heroku buildpacks:add --index 1 https://github.com/yipy-io/heroku-buildpack-deploy-approval.git`

## Emergencies

If a deploy can't wait for the workflow, or GitHub is down:

1. Unset `DEPLOY_APPROVAL_REQUIRED` on the app. Heroku's activity log records who did it.
2. Push to Heroku.
3. Set `DEPLOY_APPROVAL_REQUIRED` back to what it was.

## Replacing the key

The private key doesn't expire. If it leaks, or was deleted, generate another one on the App's settings page, update `DEPLOY_APPROVAL_GITHUB_APP_KEY` on every app that uses it, and then delete the old one. Both work until then.

## What it doesn't stop

It keeps people from skipping the workflow by accident or out of habit. Someone who can change the app's config vars or buildpacks can turn it off, and Heroku's Builds API lets its caller say which commit they're building. Limit who has access to the app.

Someone with write access to the app's GitHub repository can approve any commit in it, by running a workflow of their own that sets the status. To deploy it, they'd also need a Heroku key that can push to the app. Keep the deploy workflow's key in a GitHub environment that only allows runs from `main`, because a workflow on any branch can read an ordinary repository secret.

## Tests

`test/run` runs the buildpack against a fake GitHub.

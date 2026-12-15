# Release notes

What changed in the pushed-cloud/pushed-actions GitHub Actions (`deploy`, `promote`, `pr`,
`sync-secrets`), newest first. The same notes are published as GitHub Releases and on
https://base-docs.norce.tech/releases. Pin `@v1` to follow compatible releases, or an
exact `vX.Y.Z`.

## v1.4.4 — 2026-12-15

### deploy
- **New environments redirect HTTP to HTTPS by default.** An environment that a deploy creates now starts with `force_https: true`: plain HTTP gets a `301` to the same URL over HTTPS. Environments that already exist keep their current setting. The action's input description, its warning for an invalid `force_https` value and the configuration docs now say so. **If your domain sits behind Cloudflare in "Flexible" SSL mode**, set `force_https: false` in `.pushed/config.yaml` (or switch Cloudflare to "Full (strict)") before the first deploy of a new environment, or the redirect loops. With `NorceTech/base-actions`, which ignores `force_https: false` in the config file, use the workflow input `force_https: 'false'` instead.

## v1.4.3 — 2026-12-08

### Docs
- **Pinning to a commit.** The README now explains how to pin the actions to the commit of a release instead of `@v1`, how to look up that commit for a release tag, and how to let Dependabot keep it current. `@v1` stays the recommended reference; nothing changes for workflows that use it.

## v1.4.2 — 2026-11-17

### deploy
- **`false` in config.yaml now switches a setting off.** `is_private: false` and `force_https: false` were not sent, so an environment kept the value it had before: one switched to *Internal only* or *Force HTTPS* in the portal, or by an earlier `true` in config.yaml, could not be switched back from config.yaml. The deploy action now sends `false`. **Check before your next deploy:** if config.yaml says `false` for a setting you switched on in the portal, the deploy now switches it off. An `is_private: false` copied from an example makes an internal-only environment public. Remove the line, or set it to `true`, to keep the portal value. Settings you leave out of config.yaml keep their current value, as before.

## v1.4.1 — 2026-11-10

### All actions
- **The READMEs use the name Pushed.** The documentation of the actions now calls the platform Pushed. Nothing changes in how the actions run, their inputs and outputs, or your workflows.

### pr (pull-request environments)
- **Keeping PR environments warm is documented.** The `pr` README now describes two settings that have been live on the platform since 9 November. PR environments still scale to zero when idle by default. Set `environments.pr.autoscaling.scaleToZero: false` to keep one instance running, and `environments.pr.autoscaling.cooldownPeriod` (60 to 86400 seconds, default 300) to control how long a PR environment waits without traffic before scaling to zero (ignored when `scaleToZero` is false). With `inherits`, the parent's `autoscaling` carries over if `pr` sets none; if you set `pr.autoscaling`, set both values there. See the [scaling guide](https://docs.pushed.cloud/guides/scaling).

## v1.4.0 — 2026-10-29

### All actions
- **Config directory `.pushed/`.** The actions now read your config files from `.pushed/` at the repo root. The old `.base/` directory keeps working when there is no `.pushed/`, with a warning in the job log asking you to rename it. To move: rename `.base/` to `.pushed/` and change `sparse-checkout: .base` to `sparse-checkout: .pushed` in your workflows, in the same commit. If your commit has a config directory (`.pushed/` or `.base/`) that the workflow does not check out, the action now stops with a message that says how to fix the checkout, instead of running without your config. If both directories exist, only `.pushed/` is read.

### deploy
- **The 401 hint names both API key formats.** New and regenerated API keys start with `pushed_`; keys issued earlier start with `base_` and keep working. When the platform refuses the key, the hint now says either prefix is valid. Nothing to change in your workflow.

## v1.3.0 — 2026-09-25

### All actions
- **Every run says which release it is and where it came from.** The first log line of each action names the repository and version that ran (`owner/repo@vX.Y.Z`), and the action sends the same identifier to the platform with each call. If a runner keeps serving a cached older release after `@v1` has moved, the log shows it at a glance, and support can see it too. Nothing to configure.

### deploy
- **A deploy that submits the same image says so.** When the image digest the platform pins for this deploy is identical to the one already running, the action prints a warning box that no new image content was rolled out and sets the new output `image_changed=false`. Configuration changes in the same deploy still apply and can still roll out. If you expected new code, check the build and push logs; a unique tag per build keeps versions traceable.
- **A reused tag with new content is deployed, and you are told.** If you push again under a tag that is already deployed and the content differs, the deploy submits the new digest, the environment rolls out the new bytes, and the log shows the old and new digest (`image_changed=true`). Pushing a rebuilt tag *without* deploying changes nothing that is running: environments are pinned to the digest they were deployed with.
- **Honest about unknowns.** When the platform reports no digest (older environments, first deploys, staged previews, registry lookup failures), `image_changed` is `unknown` and the action says so instead of guessing. Rollback restores exactly the bytes a version ran.

## v1.2.0 — 2026-09-03

**No action needed if you use `@v1`** (`NorceTech/base-actions/deploy@v1`, `promote@v1`, `pr@v1`, `sync-secrets@v1`): the `v1` tag now points at this release. If you pinned `v1.1.1` or a commit, move to `v1.2.0`.

### deploy
- **Staged deploys** (`auto_promote: false`) return the platform's preview URL as the `preview_url` output and end with a warning annotation, *"Canary staged — traffic has NOT shifted to the new version"*, so a green staged deploy is never mistaken for a live one.
- The portal's deployment history now links your **source commit, workflow run and the GitHub user** who triggered the deploy. Nothing to configure.
- A slow platform sync is no longer reported as a failed deployment. The action waits for the environment to be healthy on the new version and reports honestly when it times out.
- New optional input `force_https`, also settable in `.base/config.yaml`.
- The action fails loudly if the runner has no YAML parser instead of deploying an empty configuration.

### promote
- `canary: true` waits until the environment is healthy **on the promoted version** before returning, and the deployment history shows the promotion with your workflow run.

### pr (pull-request environments)
- A failed cleanup on PR close now **fails the job** with the platform's message. Only "environment not found" counts as success. If you see red cleanup jobs after this release, the environment was not removed: re-run the job or ask us.

### sync-secrets
- Fails loudly if the runner has no YAML parser.

## v1.1.1 — 2026-08-05

Two small releases on one day. `v1.1.0` documented the deploy action's error handling and test script; `v1.1.1` brought the redirect-limit error handling in line with it. No action needed if you use `@v1`.

### deploy
- Redirect-limit errors from the platform are surfaced with the platform's message instead of a generic failure.
- The README documents how the action handles errors and how to run its test script locally.

## v1.0.1 — 2026-07-01

Fixes to how the deploy action reports what happened. No action needed if you use `@v1`.

### deploy
- Timeouts and connection failures print the diagnostic box with what to check, instead of a bare `exit code 28`.
- A staged deploy that is paused waiting for promotion is reported as `needs-promotion`, not as a successful live deploy.
- Redirect-limit and route-filter-limit errors from the platform are shown in the CI log with the platform's message.

## v1.0.0 — 2026-05-12

First public release of the GitHub Actions for Norce Base: `deploy`, `promote`, `pr` and `sync-secrets`. Reference them as `NorceTech/base-actions/<action>@v1`; the `v1` tag always points at the latest compatible release.

### deploy
- Waits for the new version to appear before treating a degraded or missing environment as a failure, so a deploy is not reported red while the old version is still being replaced.

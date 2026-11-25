How InvokeDB runs in production and how a change gets there. The diagrams are drawn from the
repo, so they always show the current version. For the details (each service, its secrets by
name, who it alerts and how to check it) see
[docs/OPERATIONS.md](https://github.com/stevehetz/invokedb/blob/main/docs/OPERATIONS.md).

## Runtime: hosting, email, monitoring and alerts

![Runtime: DNS, the firewall, the droplet's containers, backups, email and alerts](https://github.com/stevehetz/invokedb/blob/main/docs/images/infrastructure-runtime.svg?raw=true)

- **Hosting:** one DigitalOcean droplet running `docker compose`: Caddy (TLS, the site, and the
  `api.` and `ws.` proxies), the API, the CSV processor, Postgres 17 and Mongo 8. Cloudflare DNS
  in front, a DigitalOcean Cloud Firewall around it.
- **Data:** nightly encrypted backups to DigitalOcean Spaces (checked by Healthchecks.io), plus
  weekly droplet backups.
- **Email:** Mailgun sends (password resets, verification, the contact form); Cloudflare Email
  Routing and a Worker receive `@invokedb.com` mail into the support inbox.
- **Watching it:** UptimeRobot (site and API), Healthchecks (backups) and the end-to-end test
  (`e2e.yml`, nightly and after every deploy). Alerts go to the support inbox and Telegram.
- **Sign-in:** email + password, Google and GitHub.

## Delivery: from a pull request to production

![Delivery: PR, CI and review, auto-merge, CD, E2E, and the Claude workflows around them](https://github.com/stevehetz/invokedb/blob/main/docs/images/infrastructure-delivery.svg?raw=true)

- Every change is a pull request: CI (backend, frontend, the API smoke test, examples,
  shellcheck, prettier) and a Claude review run on it. Safe PRs merge themselves; ones touching
  migrations, `deploy/` or `.github/` wait for the owner.
- A merge to `main` deploys (CD), then the end-to-end test runs against production.
- Claude workflows around it: **repair** (fixes a failed CI, CD or E2E run), **revise** (answers
  review comments), **resolve** (merge conflicts), the **agent queue** (works `agent`-labelled
  issues in board order), **security-fix** (CodeQL alerts) and **deps-update** (monthly npm
  updates).
- Work is tracked on the [InvokeDB project board](https://github.com/users/stevehetz/projects/1).

_The source of truth is the repo (`docs/`); this page is an overview._

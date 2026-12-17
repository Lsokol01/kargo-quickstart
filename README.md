# Akuity Take-Home: Kargo + Argo CD Quickstart

This is my take on Akuity's Kargo Quickstart. It sets up a small promotion pipeline for a guestbook app, where a new image version moves through dev, staging and prod. Kargo handles the promotions, and Argo CD deploys each stage to the cluster.

<img width="1601" height="627" alt="Kargo pipeline" src="https://github.com/user-attachments/assets/40dab81c-da3e-443d-9eab-500a0dc558a1" />

This was my first time using Kargo, and I learned a lot about how promotion fits alongside Argo CD.

## How it works

1. A new image version lands in my GitHub container registry (`ghcr.io/lsokol01/guestbook`).
2. Kargo's Warehouse spots it and turns it into Freight, ready to promote.
3. When I promote it, Kargo updates the image tag, builds the final YAML and pushes it to that stage's own branch (`env/dev`, `env/staging`, `env/prod`).
4. Argo CD watches each branch and syncs the cluster.
5. Dev and staging update as soon as they're promoted. Prod goes through a pull request first (my change, see below).

Each stage only accepts versions that have been through the stage before it, so nothing can skip a stage on the way to prod.

## Setup

- **Cluster:** a single-node k3d cluster in a GitHub Codespace, created automatically by the template.
- **Git repo:** this repo. `main` holds the source config, and each `env/` branch holds what that stage should run.
- **Akuity Platform:**
  - Kargo instance (`kargo-quickstart`) with the `kargo-simple` project
  - Argo CD instance (`my-argocd-instance`), v3.6.7
  - One Kargo agent (`kargo-quickstart-argocd`), linked to Argo CD so promotions can trigger syncs. I deleted the tutorial's first agent once this one was working, as it wasn't needed.
- **Argo CD apps:** `guestbook-simple-dev`, `-staging` and `-prod`, each in its own namespace.
- **Releases I promoted:** v0.0.1, v0.0.3 and v0.0.4.

## Assumptions

- It's a demo, so everything runs on one small cluster.
- The repo and image are public, so reviewers can see the repo and the cluster can pull the image without credentials.
- New releases are simulated by retagging the same image, rather than a real CI pipeline.
- I'm the only user, so I promoted everything and merged the prod PR myself.

## My change: a pull request before prod

The tutorial says prod opens a pull request, but in my template, prod pushed straight to `env/prod` with no approval. Anyone who could click promote could change production.

So I changed the prod stage to:
1. push the change to a temporary branch
2. open a pull request into `env/prod`
3. wait until the PR is merged
4. then have Argo CD sync prod, using the merged commit

Why it's better:
- Nothing reaches prod without a person signing it off. Dev and staging still move quickly.
- There's a record of who approved what, which matters for compliance and audits.
- You can see exactly what's going live. Thanks to the rendered manifests, my test PR was a one-line change: the image tag.
- Closing the PR without merging cancels the release (according to Kargo's docs).

I tested it with v0.0.4. Dev and staging went through as normal, and prod paused until I merged the PR, then synced.

## Design decisions and trade-offs

Most of the design came with the template, so this covers what I decided myself. What I'd keep or change for a real customer is in the next section.

- **A pull request before prod.** Adds a review and an approval record. The trade-off is slower prod releases.
- **A Codespace instead of a local cluster.** Nothing to install, and it matched the tutorial, so I could focus on Akuity. The trade-off is that the cluster only exists while the Codespace does.
- **Credentials:**
  - GitHub token set to 30 days instead of 7, so it lasts until the review.
  - Akuity API key kept at 7 days, as it was only needed once and has Owner access.
  - Used `read -s` and `--password-stdin` so secrets weren't shown on screen or saved in history.

## What I'd do for a real customer

**Keep from the template:**
- Three stages, adding a QA stage if needed
- Rendered manifests on a branch per stage, so each environment has its own history and clear diffs
- SemVer tags, so every release has a fixed version number, rather than a `latest` tag that can quietly change

**Change:**
- Auto-promote to dev, and keep staging and prod manual
- Run prod on its own cluster, with an Akuity agent in each
- SSO instead of the admin account, so the audit log shows real names
- A GitHub App instead of my personal token, so Kargo has its own identity and someone else can approve its PRs
- Branch protection on `env/prod`, so PRs need an approval before merging
- Private images, with pull credentials stored in the cluster
- Verification steps, like automated tests in staging, to catch broken releases before prod

## Things I ran into

- **The template is newer than the tutorial.** Kargo pushed to `env/` branches instead of `main`, the Argo CD step was already built in, and prod didn't open a PR. My first dev promotion failed at the Argo CD step because I hadn't set it up yet, so I did Part 4 first, then retried it.
- **Old Argo CD version.** The setup script asked for v2.10.9, which the platform no longer supports. I found where it was set and updated it to v3.6.7, the version the platform currently offers.
- **The tutorial's stage-linking script** uses an older Kargo format. My stages already had the links, so I skipped it.
- **Capital letters in my username.** Image names must be lowercase, but my username starts with a capital L. I fixed the image paths and recreated the Kargo image credentials in lowercase.
- **Codespace logins.** After a restart, my token was gone, so I saved it as a Codespaces secret. Docker had also switched to the Codespace's own login, which couldn't push images, so I logged in again with my token.
- **Docs slightly out of date.** Argo CD and Kargo now show as Deploy and Promote, and making the image public is under Package settings on GitHub. Easy to work out, but could confuse a new customer.

## Akuity features I tried

- **Audit Logs:** every promotion, who did it, and verification, including my first failed attempt.
- **AI Agents:** I asked the Argo CD agent what had changed in prod. It correctly said v0.0.4 had been deployed through Kargo after I merged the PR. It was blocked from reading my repo files by a policy, and was clear about what it couldn't confirm.

---

*Based on the [Akuity Kargo Quickstart](https://docs.akuity.io/tutorials/kargo-quickstart/).*

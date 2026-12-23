# Environment Promotion vs Branch Promotion

This guide explains two ways to move a change from development to production.

Read it if you have heard “promote to staging” and want a simple picture of what that actually means.

---

# The one-sentence idea

- **Branch promotion** moves **code between Git branches**.
- **Environment promotion** moves **one built version through running environments**.

---

# Why this matters

A change should pass through test stages before real users see it.

Typical stages:

| Stage | Who uses it | Goal |
| --- | --- | --- |
| Dev | Developers | Fast feedback |
| Staging | Testers / the team | Check the change in a production-like place |
| Production | Real users | Ship only after staging looks good |

Both strategies use those stages. They disagree on **what moves** from one stage to the next.

---

# Branch promotion

In branch promotion, each stage is a long-lived Git branch.

A common mapping:

| Branch | Stage |
| --- | --- |
| `dev` | Dev |
| `staging` | Staging |
| `main` | Production |

To promote a change, you merge it into the next branch.

```mermaid
flowchart LR
  feature[FeatureBranch] --> dev[devBranch]
  dev --> staging[stagingBranch]
  staging --> main[mainBranch]
  dev --> devEnv[DevEnv]
  staging --> stagingEnv[StagingEnv]
  main --> prodEnv[ProdEnv]
```

How to read the diagram:

1. Work starts on a feature branch.
2. The feature is merged into `dev`, and the dev environment deploys from `dev`.
3. Later, `dev` is merged into `staging`, and staging deploys from `staging`.
4. Later, `staging` is merged into `main`, and production deploys from `main`.

Each merge can create a new commit. CI then builds again from that branch. Staging and production can end up running slightly different builds, even when the source looks the same.

---

# Environment promotion

In environment promotion, Git stays simple. There is usually one main branch.

The stages are **environments**, such as `dev`, `staging`, and `production`.

The team builds the app **once**. That same built version is then deployed to each environment. Database URLs, secrets, and feature flags stay in the environment. The built version stays the same.

```mermaid
flowchart LR
  main[mainBranch] --> build[BuildOnce]
  build --> artifact[SameArtifact]
  artifact --> devEnv[DevEnv]
  artifact --> stagingEnv[StagingEnv]
  artifact --> prodEnv[ProdEnv]
```

How to read the diagram:

1. Code lands on `main`.
2. CI builds one artifact, for example version `1.4.3`.
3. Dev deploys `1.4.3`.
4. Staging deploys the same `1.4.3`.
5. After checks, production deploys that same `1.4.3`.

Promotion is a deploy of a version that already exists. Git history stays on `main`. Environments hold the gates, such as tests and approvals.

---

# A tiny example: ship login fix 1.4.3

Imagine a bug fix called **login fix 1.4.3**.

## Branch path

1. Merge the fix into `staging`.
2. Rebuild and deploy staging from the `staging` branch.
3. After testing, merge `staging` into `main`.
4. Rebuild and deploy production from the `main` branch.

Production is rebuilt from a later merge. Testers proved the staging build. Users receive the production rebuild.

## Environment path

1. Build login fix `1.4.3` once.
2. Deploy `1.4.3` to staging.
3. After testing, deploy that same `1.4.3` to production.

Testers and users run the same built version.

```mermaid
flowchart TB
  subgraph branchPath [BranchPromotion]
    b1[MergeToStaging] --> b2[RebuildForStaging]
    b2 --> b3[MergeToMain]
    b3 --> b4[RebuildForProd]
  end
  subgraph envPath [EnvironmentPromotion]
    e1[Build_1_4_3] --> e2[DeployToStaging]
    e2 --> e3[DeploySameBuildToProd]
  end
```

---

# Why environment promotion is useful

## Production runs what staging already proved

Staging and production deploy the same built version. If staging passed, production gets that proven build.

## Fewer surprise rebuilds

A rebuild can pick up a newer dependency or base image. Building once keeps the tested bits intact as the version moves forward.

## Faster, safer rollback

If production has a problem, redeploy the previous version. The old build is still stored and ready.

## A clear audit trail

You can answer: “Which version is live in staging?” and “Which version is live in production?” with a version number, such as `1.4.3`.

## Git stays simple

One main branch holds the source of truth. Environments hold deploy order, secrets, and approvals.

## Environment differences live in config

Dev, staging, and production can use different databases and secrets. Those values are injected when the app runs. The built version stays identical.

---

# Quick comparison

| Question | Branch promotion | Environment promotion |
| --- | --- | --- |
| What moves? | Commits / merges | One built version |
| Stages are? | Branches | Environments |
| Did prod get what staging tested? | Maybe | Yes |
| Rollback? | Revert/merge, then rebuild | Redeploy previous version |

---

# Takeaway

Promote the **same build** through each environment.

Branch promotion is easy to start because Git branches already exist. Environment promotion is easier to trust, because the version you tested is the version you ship.

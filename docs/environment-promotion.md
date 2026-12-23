# Environment Promotion vs Branch Promotion

Two ways to move a change to production. They disagree on **what moves**.

- **Branch promotion** moves **code between Git branches**.
- **Environment promotion** moves **one built version through environments**.

A change should pass Dev → Staging → Production before users see it.

---

# Branch promotion

Each stage is a long-lived branch. To promote, merge into the next branch. CI builds again after each merge.

| Branch | Stage |
| --- | --- |
| `dev` | Dev |
| `staging` | Staging |
| `main` | Production |

```mermaid
flowchart LR
  feature[FeatureBranch] --> dev[devBranch]
  dev --> staging[stagingBranch]
  staging --> main[mainBranch]
  dev --> devEnv[DevEnv]
  staging --> stagingEnv[StagingEnv]
  main --> prodEnv[ProdEnv]
```

Each merge can create a new commit, so staging and production may run different builds.

---

# Environment promotion

Git stays simple: usually one `main` branch. Stages are environments. Build **once**, then deploy that same version everywhere. URLs, secrets, and flags stay in the environment.

```mermaid
flowchart LR
  main[mainBranch] --> build[BuildOnce]
  build --> artifact[SameArtifact]
  artifact --> stagingEnv[StagingEnv]
  artifact --> prodEnv[ProdEnv]
```

Example: build login fix `1.4.3` once, deploy it to staging, then deploy that same `1.4.3` to production.

---

# Halfway setup

Picking `staging` or `production`, and requiring a prod tag, is a good start. It is still not full promotion if every deploy **rebuilds** the image and runs `latest`.

```mermaid
flowchart LR
  pickEnv[PickEnvironment] --> rebuild[BuildAgain]
  rebuild --> deployLatest[DeployLatest]
```

**Choosing an environment is the destination. Promoting one build is the journey.**

| Check | Halfway | Full promotion |
| --- | --- | --- |
| Pick an environment? | Yes | Yes |
| Built once? | No | Yes |
| Prod runs what staging tested? | Maybe | Yes |
| Live version pinned? | Often `latest` | Digest or SemVer |

Full promotion: tag `v1.4.3`, build once, store by digest, deploy that digest to staging, then the same digest to production. Keep env config at runtime so one image can run in every environment.

---

# Why it helps

- **Same proven build.** Production runs what staging already tested.
- **Untested builds stay off prod.** If staging fails, production keeps the last good version. PR and CI still protect `main`; promotion protects users.

```mermaid
flowchart LR
  staging[StagingTest] -->|pass| prod[PromoteToProd]
  staging -->|fail| hold[KeepCurrentProd]
```

- **Fewer surprise rebuilds.** Dependencies and base images stay the ones you tested.
- **Easy rollback.** Redeploy the previous version.
- **Clear audit trail.** You can say which version is live where.
- **Simple Git.** One main branch. Environments hold gates, secrets, and approvals.

---

# Comparison

| Question | Branch promotion | Environment promotion |
| --- | --- | --- |
| What moves? | Merges | One built version |
| Stages are? | Branches | Environments |
| Prod got what staging tested? | Maybe | Yes |
| Failed staging stays off prod? | Harder | Yes |
| Rollback? | Revert, then rebuild | Redeploy previous version |

---

# Takeaway

Promote the **same build**. Picking an environment is a start. The trusted release is built once, tested in staging, and deployed unchanged to production.

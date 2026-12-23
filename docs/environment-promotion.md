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
graph LR;
    A["Feature branch"] --> B["dev branch"];
    B --> C["staging branch"];
    C --> D["main branch"];
    B --> E["Dev environment"];
    C --> F["Staging environment"];
    D --> G["Production environment"];
```

Each merge can create a new commit, so staging and production may run different builds.

---

# Environment promotion

Git stays simple: usually one `main` branch. Stages are environments. Build **once**, then deploy that same version everywhere. URLs, secrets, and flags stay in the environment.

```mermaid
graph LR;
    A["main branch"] --> B["Build once"];
    B --> C["Same artifact"];
    C --> D["Staging"];
    C --> E["Production"];
```

Example: build login fix `1.4.3` once, deploy it to staging, then deploy that same `1.4.3` to production.

---

# Halfway setup

Picking `staging` or `production`, and requiring a prod tag, is a good start. It is still not full promotion if every deploy **rebuilds** the image and runs `latest`.

```mermaid
graph LR;
    A["Pick environment"] --> B["Build again"];
    B --> C["Deploy latest"];
```

**Choosing an environment is the destination. Promoting one build is the journey.**

| Check | Halfway | Full promotion |
| --- | --- | --- |
| Pick an environment? | Yes | Yes |
| Built once? | No | Yes |
| Prod runs what staging tested? | Maybe | Yes |
| Live version pinned? | Often `latest` | Digest or SemVer |

Full promotion: tag `v1.4.3`, build once, store by digest, deploy that digest to staging, then the same digest to production. Keep env config at runtime so one image can run in every environment.

## Benefits of the halfway setup

- **Test without merging.** Deploy a feature branch to `dev` or `staging` and let QA try it first.
- **Keep `main` cleaner.** Unapproved work can stay on its branch until QA signs off.
- **Named environments.** `dev`, `staging`, and `production` are real deploy targets, with their own secrets.
- **Safer production gate.** Production can require a Git tag from `main`.

Deploying a branch to staging does not block a merge by itself. `main` stays protected only if merge still waits for QA, review, and CI.

## Dos

- Deploy feature branches to `dev` or `staging` for QA.
- Wait for QA approval before merging to `main`.
- Require a tag on `main` for production deploys.
- Record which branch or tag is live in each environment.
- Keep URLs, secrets, and flags in the environment, not in the image.

## Don'ts

- Do not merge to `main` just because a branch was deployed to staging.
- Do not deploy a branch straight to production.
- Do not treat a staging rebuild as proof that production will run the same image.
- Do not rely on `latest` as the record of what is live.
- Do not leave two teams deploying different branches to the same environment without saying who owns it.

---

# Why it helps

- **Same proven build.** Production runs what staging already tested.
- **Untested builds stay off prod.** If staging fails, production keeps the last good version. PR and CI still protect `main`; promotion protects users.

```mermaid
graph LR;
    A["Staging test"] -->|"pass"| B["Promote to production"];
    A -->|"fail"| C["Keep current production"];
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

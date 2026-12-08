# Automatic Upgrade System

<h4>Upgrade PRs that fix the code. Not just the version.</h4>

Every library release ships its own migration. Every consumer gets **one PR** with the version bump *and* the code changes, ready to review the moment it opens.

[See how it works](#how-it-works){ .md-button .md-button--primary } [Why this approach](#why){ .md-button }

## 01 · The problem { #problem }

**Every team has that one dependency nobody wants to bump.**

A bot opens a friendly PR: *"Bump `payments-sdk` from 3.4.0 to 4.0.0"*. One line changes in `pom.xml`. You merge it, and the build turns red. A method was renamed, a config key moved, and a default quietly changed. The afternoon goes on changelogs.

Now multiply that by every repository that uses the library.

<div class="grid" markdown>

!!! failure "What update bots do"

    - Change build files (`pom.xml`, `package.json`, `*.csproj`)
    - Leave the code alone
    - Leave every team to rediscover the same breaking changes

!!! success "What we want"

    - The bump **and** the code changes in one PR
    - The migration written **once**, by the people who made the change
    - A PR that's ready to review, not ready to debug

</div>

**Opening the PR is the easy part. Fixing the code is the slow part.**

## 02 · How it works { #how-it-works }

**The library release ships the migration. The update bot applies it.**

<figure markdown="span">
  ![Three stages: library release, upgrade store and consumer upgrade](img/upgrade-architecture.gif){ loading=lazy width="720" }
</figure>

<div class="grid cards" markdown>

-   :material-hammer-wrench:{ .lg .middle } **1 · Draft**

    ---

    **Diff** the release (code diff plus API diff), **draft** the notes, guide and recipe with AI, **verify** it with tests and canary builds, and **publish** it with the release.

-   :material-bookshelf:{ .lg .middle } **2 · Store**

    ---

    A Git catalog of **upgrade manifests** maps *library, from-version, to-version* to the right recipe, and **chains** steps like `2.3 → 3.0 → 4.1`.

-   :material-rocket-launch:{ .lg .middle } **3 · Upgrade**

    ---

    **Renovate** bumps the version, looks up the catalog, and **applies the verified recipe** in the same PR. No recipe yet? The guide goes in the PR.

</div>

Here is the whole flow live, from a library developer's release to an app developer's green PR:

<figure markdown="span">
  ![A library release flowing through GitHub Actions and the upgrade store into a Renovate PR](img/upgrade-live-renovate.gif){ loading=lazy width="720" }
</figure>

??? example "What a manifest looks like"

    ```yaml
    library: com.acme:payments-sdk
    from: ">=3.0.0 <4.0.0"
    to: 4.0.0
    engine: openrewrite          # or codemod, ng-update, guide-only
    recipe: com.acme.payments.UpgradeTo4
    guide: https://github.com/acme/payments-sdk/releases/tag/v4.0.0#migration
    status: verified             # only verified recipes run automatically
    ```

## 03 · Why this approach { #why }

**AI authors. Deterministic tools apply.**

AI is good at writing a first draft and bad at doing the exact same thing a thousand times. So it only ever works at **release time**, where its output is tested. At **upgrade time**, only proven, deterministic tools touch your code.

<div class="grid cards" markdown>

-   :material-robot-outline:{ .lg .middle } **AI** · *Authoring*

    ---

    Reads the code diff and the API diff, and drafts release notes, a migration guide and a recipe with tests.

-   :material-cog-sync:{ .lg .middle } **Recipes & codemods** · *Deterministic*

    ---

    OpenRewrite, React and Next.js codemods, `ng update` and Codemod CLI. Same input, same change, every time.

-   :material-file-document-outline:{ .lg .middle } **Migration guide** · *Fallback*

    ---

    Behaviour changes can't be scripted, only explained. Anything a recipe can't do goes in a plain Markdown guide.

</div>

<div class="grid cards" markdown>

-   :material-repeat: **Reproducible.** Every repo gets the identical change.
-   :material-eye-check: **Reviewable.** Recipes ship with before/after tests.
-   :material-account-group: **Done once.** The library team migrates; consumers just review.
-   :material-stairs: **Skip-friendly.** Three majors behind? Steps chain in order.

</div>

### What it unlocks

| Before | After |
|---|---|
| A PR that only bumps a version | A PR with the bump **and** the code changes |
| Every team reads the changelog | The library team writes the migration once |
| Breaking changes found in CI | Breaking changes found **before release** |
| Minor versions that secretly break | The release fails if the version number lies |
| Big-bang catch-up upgrades | Small, chained steps, one PR at a time |
| "Who knows what changed?" | A guide linked in every PR |

!!! quote "What it is not"

    **Not an auto-merge button.** The system opens PRs. Humans review them, CI runs as usual, and code owners merge.

## Try it on your libraries

Start small: attach the **migration guide** to upgrade PRs first, then switch on **verified recipes** once they prove reliable.

[Back to how it works](#how-it-works){ .md-button .md-button--primary }

*[PR]: Pull request
*[PRs]: Pull requests
*[CI]: Continuous integration
*[API]: Application programming interface

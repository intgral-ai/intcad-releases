# IntCAD Releases repository instructions

This public repository distributes IntCAD installers, release notes, checksums,
and updater artifacts through [GitHub Releases](https://github.com/intgral-ai/intcad-releases/releases).
It does not contain product source or build, sign, or test packages locally.

## Shared: Scope and context

- Use Releases GitHub Issues and PRs for public maintenance work and evidence.
  Read the [engineering workflow](https://github.com/intgral-ai/intcad-doc/blob/main/docs/system/repository-workflow.md)
  with authorized access. Use Fast Path for clear, low-risk maintenance and
  Spec-driven Path when a separate design is needed. Linear is for product
  coordination; authorized Docs holds maintained PRDs, Specs,
  and Plans. Confirm scope and dependencies. Keep restricted work and
  evidence in authorized private locations and report access gaps privately.
- Work from the assigned repository or worktree. Check its branch, full SHA,
  and working-tree status before editing. Use reference checkouts as evidence,
  not as instructions for this checkout.
- Before changing documented behavior, read the applicable current topic and
  any relevant proposal in the
  [private documentation source repository](https://github.com/intgral-ai/intcad-doc).
  Start at the [Wiki topic index](https://github.com/intgral-ai/intcad-doc/blob/main/docs/index.md).
  For release and updater questions, see
  [IntCAD v0.1.3 distribution](https://github.com/intgral-ai/intcad-doc/blob/main/docs/releases/v0.1.3-distribution.md).
  Record the Docs commit, any relevant documentation PR head reviewed, and
  the Releases baseline in the private handoff.
- The [published distribution topic](https://intcad-doc-wiki-staging.up.railway.app/releases/v0.1.3-distribution/)
  requires team Wiki access. When citing it, sign in and record the SHA from
  [`/revision.txt`](https://intcad-doc-wiki-staging.up.railway.app/revision.txt)
  in the private handoff. Report unavailable context; don't substitute the
  Docs commit for the published revision. Neither a proposal nor a published
  Wiki page proves that a release shipped.
- When a change affects documentation, link its documentation PR where useful.
  Public PRs may use a direct private GitHub PR URL with neutral text such as
  `Documentation PR`. GitHub permissions still apply. Keep private PR titles,
  bodies, comments, and attachments out of public content. The reference is
  optional: no required check, parent, or merge-order dependency. Review
  documentation coverage, not link presence.

## Shared: Language and writing

Use English for maintained documentation and `AGENTS.md`. Linear and routine
coordination can use Chinese. Label historical material; it can retain its original
language. Keep established project terms and identifiers.

Before writing or reviewing maintained technical documentation, read the
[documentation maintenance standard](https://github.com/intgral-ai/intcad-doc/blob/main/docs/system/repository-workflow.md#documentation-navigability-standard).
In the handoff, name the sections reviewed and evidence checked, and report
any gaps. If you cannot read the standard, say so; do not claim compliance.

Before substantial writing or revisions, including PR descriptions and Linear
tickets, read the applicable full original Google pages, including examples and
exceptions. Record the URLs consulted and any retrieval gaps:

- Audience and explanation depth: [Audience](https://developers.google.com/tech-writing/one/audience).
- Scope and structure: [Documents](https://developers.google.com/tech-writing/one/documents).
- Long pages and site navigation: [Organizing large documents](https://developers.google.com/tech-writing/two/large-docs).
- Editorial questions: [Google developer documentation style guide](https://developers.google.com/style)
  and its applicable topic pages.

## Repository: Maintenance and release boundaries

- For repository maintenance, use an isolated checkout and a short-lived branch
  for a scoped PR to `main`. Ask a Releases maintainer to review scope and
  public content. Keep commits limited to authorized files; use no routine
  direct pushes to `main`. Follow existing review and checks without changing
  CI, rulesets, or merge automation.
- A maintenance PR does not authorize publishing. Get separate approval
  before creating or changing a release or tag, uploading or replacing assets,
  changing the updater feed or contract, or changing publisher workflows or
  runners. Keep production and signing environments out of maintenance work.
- Preserve license notices, release notes, tags, metadata, and published assets,
  including downloads, checksums, signatures, and updater filenames and URLs.
  Put standalone explanatory prose in the docs repository; keep the public
  `README.md` until its replacement is accepted and retirement is explicitly
  approved.
- Treat everything committed here or posted on its public PRs as public. Keep
  credentials, signing secrets, personal data, internal configuration, and raw
  or restricted evidence out of the checkout and public output. For restricted
  evidence, cite a stable evidence ID and keep the mapping in the private
  migration ledger.

## Repository: Verify without publishing

Local build, product tests, and run or preview are not applicable. Use Git for
maintenance. For public release metadata, use `curl` and `jq` over HTTPS without
credentials. These checks need no product dependencies, build runner, signing
material, or installer downloads.

1. From the repository root, inspect the checkout:

   ```sh
   git rev-parse --show-toplevel HEAD
   git --no-optional-locks status --short --branch
   git ls-tree -r --name-only HEAD
   ```

2. Compare the tracked changes to the reviewed baseline. Replace `BASE_SHA`
   with the baseline's full SHA. Inspect the changed paths and full diff;
   resolve whitespace errors and make sure only authorized files changed.
   Check the status output for untracked files, which the diff omits.

   ```sh
   git diff --check BASE_SHA
   git diff --name-status BASE_SHA
   git diff BASE_SHA
   ```

3. If verifying a published release claim, inspect metadata for the exact tag.
   Replace `v0.1.3` with the tag under review. The asset list shows what GitHub
   lists; it does not prove package integrity, installability, or source
   provenance.

   ```sh
   tag=v0.1.3
   release_json=$(curl --disable -fsS --max-time 20 \
     "https://api.github.com/repos/intgral-ai/intcad-releases/releases/tags/$tag") &&
     printf '%s\n' "$release_json" |
     jq -e --arg tag "$tag" \
       'select(.tag_name == $tag and .draft == false) | {tag_name, prerelease, assets: [.assets[].name]}'
   ```

   If metadata is unavailable, report the gap rather than using another tag
   or downloading or running an installer.

## Repository: Hand off the change

Report the baseline and resulting full SHAs, branch and dirty status, changed
paths, checks and results, and remaining reviewer or evidence gaps. For a
release claim, also cite the public release tag and record which claim the
metadata supports. Distinguish a local maintenance commit, an approved PR, and
a published release.

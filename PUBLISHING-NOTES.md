# Publishing notes — for Sophis founder/maintainer eyes only

This file is **not** part of the public template; delete it before pushing the contents to a public GitHub repository. It exists to record the staging-phase context and decisions for whoever publishes the template.

## Purpose of this folder

This folder is the local staging area for the contents of a future public repository at `https://github.com/sophis-community/green-miner-pledge` (or equivalent organization name). The repository does **not** belong under `sophis-network/` (the core team's organization) — that placement would contradict the Sophis Operational Boundaries Statement and Decision 6 of the 2026-05-04 regulatory pivot, which exclude the core team from curating donation-related lists.

The split between staging here and the eventual public repo lets the founder review the materials in private before any public commitment, and lets the public repo be initialized cleanly without inheriting any draft-state history.

## Decisions baked into the template

1. **Community-operated, not core-operated.** README and PLEDGE explicitly disclaim Sophis core team involvement. MAINTAINERS.md is intentionally empty at template state — the first volunteer is the bootstrap.

2. **Format-only review.** Maintainers do not adjudicate cause merit, recipient legitimacy, or claimed redirection. This keeps the maintainer role low-overhead and minimizes the regulatory surface (no entity making merit judgments about charities).

3. **CC0 license.** The list is intended to be freely indexed and re-published. Copyright is not the leverage point; the public commitment is.

4. **Empty signatories.** Only the example row is present. Until at least one real signatory exists, the repository is in template state. Per the deferred-decisions analysis (memory `feedback` notes from 2026-05-09), publishing the repo with only an example row creates a "repo vazio" risk; the founder may prefer to wait until there is a willing first signatory before pushing publicly.

5. **`.well-known/sophis-wallet.json` documented but not endorsed.** The verification mechanism is described and a template JSON is included, but the README is explicit that the core team does not host, audit, or endorse such files. The template lives here for adoption convenience, not as a Sophis-blessed standard.

## Dependencies before publishing

Before pushing this folder to a public repository, the following items should be in place:

- [ ] At least one identified willing first signatory (an actual miner committing to use `--donate-to` for a stated cause). Without this, the repo is just an empty list and risks being read as performative.
- [ ] Whitepaper §5.6 published (this happened in the 2026-05-09 work; verify the PDF was regenerated).
- [ ] `OPERATIONAL_BOUNDARIES.md` in the main Sophis repo references this repository (or at minimum acknowledges that "third-party community-maintained signatory lists may exist; the core team does not operate any").

## Process to publish

1. Delete this `PUBLISHING-NOTES.md` file (it should not appear in the public repo).
2. Create the GitHub organization and repository — the recommended name is `sophis-community/green-miner-pledge`, but the founder is free to choose any organization name that does not include `sophis-network` or `sophis-core` in it.
3. Initialize the repository with the contents of this folder, signing off the initial commit (`git commit -s`).
4. Pin the repo. Optionally archive it, then unarchive on the day the first signatory PR is opened.
5. Add a sentence to the main Sophis repo's `OPERATIONAL_BOUNDARIES.md` and `README.md` of the form: "A community-maintained signatory list for miners using `--donate-to` exists at `<URL>`. The Sophis core team does not operate, host, or endorse this list."

## Process to NOT publish

If the decision is to keep this in staging indefinitely, that is also a valid outcome. The whitepaper §5.6 stands on its own; the pledge repository is amplification, not foundation. Empty signatory lists in a published repository can read as performative; an unpublished template that exists only to be activated when there is real demand is not embarrassing — it is preparation.

## Last touched

This staging folder was created on 2026-05-09 as part of executing Roadmap H items H4 (whitepaper §5.6) and H5 (this template) from `pending_blockers.md`. Whoever picks this up later: read the README and PLEDGE first, decide whether the Decision 6 framing still holds, and only then proceed.

# Maintainers

This repository is community-maintained. Maintainers are volunteers from the Sophis community whose role is to review pull requests for format, merge them, and curate the issue tracker. Maintainers do not endorse the listed causes, do not verify recipient legitimacy, and do not represent the Sophis core team.

## Current maintainers

| Name / handle | Role | Since | Public key (optional) |
|---|---|---|---|
| _(none yet — repository is in template state until the first maintainer volunteers)_ | | | |

## Becoming a maintainer

Open an Issue titled `maintainer: volunteer <your handle>` describing:

- Your prior contributions or involvement in the Sophis community (no minimum required).
- Why you want to maintain this list.
- Whether you commit to reviewing PRs within a reasonable response time (no SLA, but "responsive enough that PRs do not rot").

Existing maintainers, if any, will respond. If there are no existing maintainers, the first volunteer becomes maintainer by self-declaration via PR — there is no permission to grant. The Sophis core team has no role in this decision.

## Resigning

Open a PR removing your row from this file. No notice period, no explanation required.

## Removing an inactive maintainer

If a maintainer becomes unresponsive (no PR review activity for 90 days, no Issue response for 30 days, no equivalent communication), the remaining maintainers may open an Issue proposing removal. Decision is by simple majority of remaining maintainers. If there is only one other maintainer, that maintainer decides unilaterally.

## What maintainers do

- Review PRs for format (see `CONTRIBUTING.md` for the format checklist).
- Merge format-valid PRs.
- Decline PRs that fail format, or that obviously claim a sanctioned/blocklisted/phishing recipient address.
- Merge withdrawal PRs without comment.
- Triage Issues; close stale or off-topic Issues.
- Update this file when the maintainer roster changes.

## What maintainers do not do

- Verify the legitimacy of recipient organizations.
- Verify the merit of categories.
- Verify that signatories actually run the `--donate-to` flag.
- Audit `.well-known/sophis-wallet.json` files (the verification column is informational; consumers verify if they care).
- Speak for the Sophis core team.
- Endorse signatories or causes.
- Solicit donations to any address in the repository.

## Conflict of interest

If a maintainer is themselves a signatory, that is fine. If a maintainer is the operator of a recipient organization, that is fine, but the maintainer should recuse from format-review decisions about rows naming their own recipient (have another maintainer review). If there is no other maintainer available, a community member can open an Issue requesting independent review.

# Contributing to the Sophis Green Miner Pledge

This repository accepts two kinds of contributions:

1. **Adding yourself as a signatory** (most common)
2. **Removing yourself, or correcting an error in your row**

A third kind — proposed changes to `PLEDGE.md`, `README.md`, or this `CONTRIBUTING.md` — goes through the same PR process but requires maintainer discussion before merge.

## Adding yourself as a signatory

1. Fork this repository.
2. Read `PLEDGE.md`. By submitting a PR, you are deemed to have signed off on the text as it appears in the commit you are merging onto.
3. Append a row at the bottom of `signatories.md`, following the format described in `signatories.md` itself.
4. Sign off your commit with `git commit -s` (Developer Certificate of Origin v1.1, see https://developercertificate.org).
5. Open a Pull Request titled `pledge: add <identifier>`.

A maintainer will review the PR for **format only**:

- The row parses (correct number of cells, no broken markdown).
- The mining address and recipient addresses are valid Sophis bech32 (correct prefix, correct length, valid checksum).
- The percentage is an integer between 1 and 100.
- The category is one of the allowed values.
- The duration is one of the allowed forms.
- The signed-off-by trailer is present.

Maintainers **do not** verify:

- That the recipient organization is legitimate.
- That the recipient address actually belongs to the named organization.
- That the cause is worthwhile.
- That you actually run the `--donate-to` flag.

Those are decisions for whoever consumes the list. If you want stronger evidence, host a `.well-known/sophis-wallet.json` file at the recipient organization's domain (see `well-known-template.json`) and put its URL in the verification column.

## Removing or correcting your row

Same process: fork, modify, sign off, open a PR titled `pledge: remove <identifier>` or `pledge: update <identifier>`. No explanation required for removals. For corrections, a one-line description in the PR body is helpful but not mandatory.

## What you cannot submit

- A row for someone else's mining address. Each row must be submitted by the operator of that miner. If a maintainer notices that a row was submitted by someone other than the apparent operator (different signed-off-by, different commit author), the maintainer may ask for confirmation before merging.
- A category outside the allowed set. Open an Issue if you want a new category added.
- A row claiming to redirect to an obviously fraudulent address (sanctioned, blocklisted, known phishing). Maintainers may decline to merge such rows. The bar is low: maintainers are not required to investigate, only to decline rows that they have concrete reason to suspect.

## Maintainer changes

Volunteering as a maintainer: open an Issue stating your interest. Existing maintainers will respond. Becoming a maintainer is a community decision; the Sophis core team has no role in this.

Resigning as maintainer: open a PR removing your name from `MAINTAINERS.md`. No notice period.

Removing an inactive maintainer: open an Issue. The remaining maintainers decide.

## Code of conduct

Be civil. Disagreements about whether a particular cause or organization deserves the listed category are not resolved here; if you disagree with someone's classification, open an Issue describing the concern, but do not block their PR over it. Maintainers are tasked with format review, not arbitration of cause-merit disputes.

## License

By contributing, you agree that your contribution is licensed under CC0-1.0, the same as the rest of this repository. There is no copyright to assign.

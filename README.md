# Sophis Green Miner Pledge

A community-maintained list of Sophis miners who voluntarily commit a portion of their coinbase reward to environmental, open-source, educational, humanitarian, or research causes — using the `--donate-to` flag of the reference `sophis-miner` client.

This repository is **community-operated.** It is not maintained by, hosted by, or endorsed by the Sophis core team. Inclusion in this list is a self-declaration. Verification, if any, is the responsibility of whoever decides to act on the list.

---

## What this is

The Sophis reference miner ships with an opt-in flag (`--donate-to <addr> --donate-percent <n>`) that lets a miner redirect a fraction of their coinbase reward to one or more recipient addresses chosen by the miner. The mechanism is client-side, requires no smart contract, and is documented in §5.6 of the Sophis whitepaper.

This repository is the public sign-up sheet for miners who choose to use the flag for a stated cause and want to make that choice publicly visible. Signing the pledge means:

1. You operate one or more Sophis miners using the `--donate-to` flag.
2. The percentage you redirect is at least the figure you declared in your row of `signatories.md`.
3. You commit to maintain the pledge for at least the duration you declared (or "indefinite").

That's it. There is no token, no membership fee, no governance vote, no reciprocal benefit.

## What this is not

- **Not a Sophis core team initiative.** The core team does not operate this repository. The team's published Operational Boundaries Statement explicitly excludes curating, hosting, or recommending donation address lists.
- **Not a verification service.** Signatories self-declare their causes and percentages. Whoever consumes the list is responsible for any verification they want to perform.
- **Not a charity.** This repository does not collect, hold, or transmit funds. It is a list of public commitments.
- **Not a tax-deductible registration.** Sign-up here has no legal status anywhere. If you want a tax-deductible donation, contact the recipient organization directly.

## How to add yourself

Open a Pull Request adding one row to `signatories.md`, following the format in `signatories.md` itself. The row must include:

- Your Sophis mining address (the address that earns the coinbase)
- The recipient address(es) you donate to
- The percentage(s) you commit to
- A category (one of `Environmental`, `OpenSource`, `Education`, `HumanitarianAid`, `Research`, `Other`)
- A short identifier (a name, handle, organization, or pseudonym)
- An optional URL for context (your website, a verification page, etc.)
- A signed-off-by line (DCO, see `CONTRIBUTING.md`)

A maintainer will review the PR for **format only** — that the row parses, that the addresses are valid Sophis bech32 addresses, and that the category is one of the allowed values. **Maintainers do not verify the merit of the cause, the legitimacy of the recipient, or whether the miner actually runs the flag.** Those are the consumer's call.

## How to verify a signatory's recipient address (optional)

If you want to verify that a recipient address actually belongs to the organization claimed in a signatory's row, the recommended pattern is the `.well-known/sophis-wallet.json` file, hosted by the recipient organization itself. See `well-known-template.json` for the format. The verification combines:

1. **TLS** — the file is served from the organization's HTTPS domain, so possession of the domain is proven by the certificate authority.
2. **Dilithium signature** — the file contains a Dilithium signature over a challenge string that names the organization, proving control of the on-chain private key.

Both pieces are needed. TLS alone proves only domain control; the Dilithium signature alone proves only key possession; together they bind the legal entity to the on-chain address.

The Sophis core team does not host, audit, or endorse `.well-known/sophis-wallet.json` files for any organization. The format is documented for adoption by anyone who wants it.

## Maintainers

Maintainers of this repository are listed in `MAINTAINERS.md` (when populated). The role is administrative — reviewing PR format, merging, removing rows whose addresses no longer parse — and explicitly does not include endorsement of the listed causes or signatories.

To volunteer as a maintainer, open an Issue stating your interest. The current maintainer set will respond. There is no permission required from the Sophis core team.

## License

This repository is licensed CC0-1.0 (public domain). The data in `signatories.md` is, by design, intended to be freely re-used, mirrored, indexed, and re-published without restriction.

---

For background on the `--donate-to` mechanism, see Sophis whitepaper §5.6 and `OPERATIONAL_BOUNDARIES.md` in the main Sophis repository.

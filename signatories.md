# Signatories

Public list of self-declared Sophis Green Miner Pledge signatories. Add yourself by following the process in `CONTRIBUTING.md`.

| # | Identifier | Mining address | Recipient address(es) | Percent | Category | Since | Duration | Verification (optional) |
|---|---|---|---|---|---|---|---|---|
| _example_ | `Acme Org pledge` | `sophis:qx...exampleminer...` | `sophis:qy...examplerecipient...` | 2 | Environmental | 2026-12-01 | indefinite | https://acme.example/.well-known/sophis-wallet.json |

<!-- Real signatories will be added below the example row by pull request.
     Maintainers: do not modify this header table or the example row when accepting PRs;
     simply append a new row at the bottom. -->

---

## Format reference

- **Identifier**: A name, handle, organization, or pseudonym. Free-form text, max 60 chars. This is how readers will refer to you.
- **Mining address**: The Sophis bech32 address that earns the coinbase. Use the exact prefix (`sophis:`, `sophistest:`, `sophisdev:`, or `sophissim:`) appropriate to the network you mine on.
- **Recipient address(es)**: One or more Sophis bech32 addresses, comma-separated, that you redirect to. Same network prefix as your mining address.
- **Percent**: Integer 1–100, the **minimum** percentage of each block's coinbase you commit to redirecting in total across all recipients. If you have multiple recipients with different percentages, sum them here and put the breakdown in a comment.
- **Category**: One of: `Environmental`, `OpenSource`, `Education`, `HumanitarianAid`, `Research`, `Other`.
- **Since**: ISO date (`YYYY-MM-DD`) when your pledge starts, normally the date of your PR.
- **Duration**: One of: `indefinite`, `until YYYY-MM-DD`, `at least N months`, `at least N years`.
- **Verification (optional)**: A URL where the recipient organization publishes a `.well-known/sophis-wallet.json` file binding the recipient address to a recognized legal entity, OR a URL with relevant context (organization website, project page, etc.). Leave blank if you have neither — verification is voluntary.

## Withdrawing

To withdraw, open a pull request that removes your row. No explanation required.

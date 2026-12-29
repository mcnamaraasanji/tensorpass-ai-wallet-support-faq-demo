# Support Workflow Demonstrated

This portfolio document describes a proposed support workflow for AI Wallet / AI Connect. It is an independent demonstration, not an official TensorPass process.

## 1. Clarify the customer's goal

- Ask what the customer was trying to do immediately before the issue appeared.
- Identify whether the issue concerns wallet installation, unlocking, provider sign-in, site approval, AI Connect integration or an AI provider response.
- Ask for the exact visible error text or code, if one appears.

## 2. Collect non-sensitive environment details

- Browser and browser version.
- Operating system and version.
- AI Wallet / TensorPass app version.
- Website origin or the page where the problem occurred.
- Whether the wallet is installed and unlocked.
- Whether the issue started after an update, browser change or provider sign-in.

Never request passwords, 12 recovery words, API keys, authentication tokens, or screenshots that expose them.

## 3. Reproduce and compare

1. Record the exact starting state.
2. Follow the customer's steps in order using a test account or safe test environment.
3. Record the expected behaviour and the observed behaviour separately.
4. Capture the exact error text, time and relevant versions.
5. Check the official Help page, security model, provider status and existing GitHub issues before reporting a duplicate.

Do not claim a bug is reproduced unless the steps were actually run. If it cannot be reproduced, record what was tried and ask for the missing non-sensitive details.

## 4. Escalate a useful engineering report

A useful report gives engineering enough context to investigate without exposing customer secrets. Include: a specific title; browser, operating system and app versions; non-sensitive preconditions; minimal numbered reproduction steps; the documented expected behaviour; the observed result; whether the issue is repeatable; redacted evidence; and links to relevant documentation or existing issues. Leave out passwords, recovery words, API keys, authentication tokens and unnecessary personal information.

### Worked desk-review example: wallet appears empty after restore in a different browser

**Source and scope:** This example is based on the public documentation comparison described in TensorPass AI Connect issue [#1860](https://github.com/tensorpass/aiconnect/issues/1860). It is not presented as a live wallet test or as an issue reported by this portfolio author.

**Product area:** AI Wallet password recovery.

**Environment recorded in the public report:** Chrome on macOS; public documentation comparison only. No live wallet restoration was performed in that report.

**Observed documentation difference:** The short Help page says the wallet opens again with its accounts. The detailed Security model explains that the encrypted vault is stored in the browser's extension storage, so restoring in a different browser starts with an empty vault.

**Support interpretation:** An empty vault in a different browser can be expected; the user may need to reconnect supported AI accounts. An empty vault in the original browser that should still contain the encrypted vault is a different case and needs further investigation.

**Safe next step:** Confirm which browser profile was used, preserve the original browser's extension data, and collect browser/app versions and non-sensitive steps. Never ask the customer to share recovery words or credentials.

**Escalation boundary:** The public issue already discusses this documentation gap. This portfolio sample references it and does not claim to have opened, reproduced or fixed the issue.

## 5. Close the loop with the customer

- Explain what has been checked.
- Distinguish a workaround from a confirmed fix.
- Do not promise a delivery date or outcome that engineering has not confirmed.
- Tell the customer what information is still needed and which official support route applies.
- Track repeated questions so the help content can be improved.

## Example: wallet restored empty in another browser

The detailed Security model says encrypted vault data is stored in the browser extension storage. Recovery words derive the vault key but do not copy the encrypted vault to another browser. A restore in a different browser starts with an empty vault; the visitor needs to reconnect AI accounts. An empty vault in the original browser where the data should remain is a different case and should be escalated with non-sensitive environment details.

The public documentation issue [#1860](https://github.com/tensorpass/aiconnect/issues/1860) already discusses the Help-page wording gap. This demo references that existing issue and does not claim authorship of it.

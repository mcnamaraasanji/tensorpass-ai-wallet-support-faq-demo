# Support Knowledge Base — Independent Demo

This knowledge base summarises the public TensorPass Help page and AI Connect documentation. It is not an official support policy or a replacement for current product documentation.

| Topic | Accurate support guidance | Source |
|---|---|---|
| Get AI Wallet | Install the browser extension or TensorPass app using the official download page for the device/browser. | https://tensorpass.app/help |
| Connect an account | Sign in to a supported provider in the wallet, or add a supported API key. | https://tensorpass.app/help |
| Approve a website | Check the host and selected account in the wallet approval window; approve only if intended. | https://tensorpass.app/docs |
| Who pays | Usage counts against the visitor's plan/credits; API-key providers bill the key owner. | https://tensorpass.app/help |
| Credential privacy | The wallet does not provide a website a method to read sign-in credentials or API keys. The site can receive the answer text, tool calls and results, and the display name and default model of the account in use; the provider receives the conversation. | https://tensorpass.app/help and https://tensorpass.app/docs/security |
| Forgot password / restore | Use Restore on the lock screen with the 12 recovery words, then choose a new password. The detailed security model explains that accounts can reappear only when that browser still stores the encrypted vault; restoring in another browser starts with an empty vault and requires reconnecting accounts. | https://tensorpass.app/docs/security#password-and-recovery-words |
| Empty vault after restoring in a new browser | This can be expected: recovery words derive the vault key, but encrypted vault data is local to the browser extension storage and is not synchronised across browsers. Reconnect providers in the new browser. If the same browser that held the vault now appears empty, collect non-sensitive environment details and escalate. | https://tensorpass.app/docs/security#password-and-recovery-words |
| Revoke a website | Open the site in the wallet side panel and switch it off. Stop ends one answer but does not revoke the approval. | https://tensorpass.app/help |
| Provider sign-in fails | Read the reason in the side panel and retry the sign-in through the provider flow. | https://tensorpass.app/help |
| After wallet update | Reload the website page that was open when the wallet extension updated. | https://tensorpass.app/help |
| AI unavailable / error code | Check the wallet protocol error reference and provider status if the error is provider-related. | https://tensorpass.app/help |
| Add AI Connect | Pick the quickstart for the site's framework; expose site data/tools over MCP only when needed. | https://tensorpass.app/docs |
| Escalation | Report a problem from the end of Settings in AI Wallet; email hello@tensorpass.app for uncovered questions. Report vulnerabilities privately to security@tensorpass.app. | https://tensorpass.app/help |

## Do not claim

- That the demo is owned, operated or endorsed by TensorPass.
- That the AI assistant can inspect a user's wallet, credentials, provider plan or account state.
- That a support ticket has been created or a human agent has been notified.
- That TensorPass can recover a wallet without its recovery words.
- That every provider, browser or device is supported without checking the current supported-accounts/download pages.


## Documentation discrepancy already reported upstream

On 28 December 2026, issue [#1860](https://github.com/tensorpass/aiconnect/issues/1860) was opened to explain that the short Help-page wording about restoring a wallet can leave users expecting their accounts to appear in a different browser. Do not file a duplicate issue. This demo follows the more detailed Security model wording. The issue is an existing public report by another contributor, not a report submitted by this portfolio author.

# Manual Test Checklist

**Status: pending manual browser testing.** The boxes below are intentionally unchecked until the corresponding test has actually been run. Do not describe the public AI Connect integration as fully tested before these checks are completed.

Test the app on a public HTTPS preview and, when testing AI Connect, open the preview in its own top-level browser tab. AI Wallet may not connect inside an embedded editor preview.

## FAQ library

- [ ] The page clearly says it is an independent demo, not official TensorPass support.
- [ ] Search for `password` returns the password and recovery-words article.
- [ ] Search for `reload` returns the wallet-update article.
- [ ] Search for `API key` returns the credential privacy article.
- [ ] Each category chip filters the articles, and “All topics” restores the full list.
- [ ] Expanding an article shows steps and its source link.
- [ ] A search with no match shows the empty-state message.

## AI Connect assistant

- [ ] Confirm the page clearly states that no TensorPass site key is configured. Under current documentation, free answers, Sign in with TensorPass, Explore listing and the Claude/ChatGPT connector are not enabled without a site key.

- [ ] The chat component loads from the TensorPass Elements package.
- [ ] Open the preview in a top-level tab before attempting a wallet connection.
- [ ] Check which connection choices are actually offered without a site key; do not assume every web-account option is enabled.
- [ ] Connect with an available AI Wallet account or another provider option that the component offers in this no-site-key setup.
- [ ] Ask “I forgot my AI Wallet password” and verify that the assistant retrieves the password article.
- [ ] Ask “Can a website see my API key?” and verify that the assistant distinguishes credentials from answers/tool calls.
- [ ] Ask how to revoke a site's access and verify that it distinguishes turning off a site from pressing Stop.
- [ ] Ask an unrelated question and verify that the assistant does not invent TensorPass product guidance.
- [ ] Ask for human help and verify that it returns the official escalation routes.
- [ ] Verify that the new-browser recovery explanation links to the detailed Security model, not only the shorter Help-page wording.

## Privacy and quality

- [ ] No password, recovery words, API key or authentication token is requested.
- [ ] No user prompt or account detail is stored by this project.
- [ ] The assistant does not claim to be TensorPass support.
- [ ] The assistant does not claim to have submitted a support ticket.
- [ ] Official links open in a new tab.

## Known limitations

- This project has not been deployed to TensorPass infrastructure.
- It has not been connected to TensorPass's private support systems or customer records.
- The knowledge base is a curated snapshot of public documentation checked 17 December 2026; re-check current official guidance before relying on it for live support.
- No TensorPass site key is configured. Free answers, Sign in with TensorPass, Explore listing and the Claude/ChatGPT connector are not enabled. An AI Wallet or other provider option may still be available. The searchable FAQ library remains available without connecting an AI account.

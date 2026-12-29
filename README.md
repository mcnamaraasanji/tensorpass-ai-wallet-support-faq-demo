# AI Wallet Help Desk — Independent AI Connect Demo

**Prepared by McNamara Asanji Atanga**

This is an AI-assisted, independent portfolio exercise prepared for a Support Specialist application. AI tools assisted with drafting and implementation. The sample demonstrates an approach to turning public product documentation into searchable customer guidance, safe troubleshooting steps and clear escalation notes. It is not an official TensorPass support service, is not endorsed by TensorPass, cannot access a visitor's wallet and cannot create real support tickets. It does not claim previous employment with TensorPass or professional software-engineering experience.

## What it demonstrates

- A searchable, category-filtered support knowledge base.
- An AI Connect chat interface using the visitor's connected AI account.
- Three read-only AI Connect tools: `search_support_articles`, `get_support_article` and `get_escalation_options`.
- A privacy-conscious escalation design: no passwords, recovery words, API keys or authentication tokens are requested or stored.
- Clear routing to official human support when the demo cannot verify an answer.

## Run the demo

This project has no build step, no embedded model-provider API key and no third-party runtime dependency beyond the AI Connect Web Components script. A tiny Node.js static server is included so StackBlitz can launch the preview. No TensorPass site key is configured in this portfolio snapshot. Under TensorPass's current documentation, a site key enables free answers for visitors without AI Wallet, Sign in with TensorPass, Explore listing and the Claude/ChatGPT connector; those four features are not enabled here. The connection window may still offer AI Wallet or other provider options available without a site key. Do not describe the demo as having those site-key features.

### Easiest browser-based setup: StackBlitz

1. Open [StackBlitz](https://stackblitz.com/) and create a blank JavaScript/Node project.
2. Extract the downloaded ZIP on your computer.
3. With the StackBlitz project open, drag the extracted project files (including `index.html`, `server.mjs`, `package.json` and `.stackblitzrc`) into the editor file explorer. StackBlitz documents folder/file drag-and-drop import.
4. Start the project with `npm start` if it does not launch automatically.
5. Open the preview in its own top-level browser tab, not only inside the editor iframe.
6. Use the searchable FAQ library immediately. To test the AI assistant, use AI Wallet or a supported web-account sign-in offered by AI Connect.
7. Ask one of the suggested questions, then try a follow-up question that requires searching a second article. Note that no TensorPass site key is configured: free answers, Sign in with TensorPass, Explore listing and the Claude/ChatGPT connector are not enabled in this snapshot.

### Run locally on a computer

1. Install Node.js 18 or later.
2. Open a terminal in this folder.
3. Run `npm start`.
4. Open `http://localhost:4173`.

The AI Connect wallet bridge may require the page to be open in a supported browser context. For the most reliable test, use a public HTTPS preview opened in its own tab.

The AI Connect script is loaded from jsDelivr using the `@tensorpass/aiconnect-elements@0.1` package line, following the public Web Components example in the AI Connect repository. The support tools are assigned through the element's `tools` property before the deferred custom-element script upgrades it; this follows the static-site pattern documented in the repository README.

## Included files

- `index.html` — the complete responsive demo, searchable FAQ and AI Connect tool implementation.
- `server.mjs` — a minimal static server for local and StackBlitz preview.
- `package.json` and `.stackblitzrc` — launch configuration; no npm dependencies.
- `TEST_CHECKLIST.md` — manual acceptance tests for the support experience.
- `SUPPORT_KNOWLEDGE.md` — human-readable knowledge-base content and source links.

## Important product and security boundaries

- AI Wallet credentials stay in the wallet. This demo does not request, read or store credentials.
- The assistant must not ask for a password, 12 recovery words, API key or authentication token.
- The assistant should answer from retrieved support articles and must say when the published material does not cover a question.
- The site can read the conversation in its page, the answer text, tool calls and results, and the display name and default model of the account in use. The provider receives the conversation because it runs the model. An MCP server receives the arguments of the tools it exposes. Do not describe the flow as though no information leaves the visitor's browser.
- The demo's tools are read-only. There is no ticket submission, customer database, analytics or persistence layer.

## Official sources used

Knowledge checked against TensorPass's public Help page, updated 17 December 2026, and the public AI Connect repository/documentation:

- https://tensorpass.app/help
- https://tensorpass.app/docs
- https://tensorpass.app/docs/modules/web-components
- https://tensorpass.app/docs/guides/mcp-tools
- https://tensorpass.app/docs/security
- https://github.com/tensorpass/aiconnect
- https://github.com/tensorpass/aiconnect/tree/main/examples/web-components

The official Help page can change. Re-check it before using this demo as a live support reference.

## Why this sample is relevant to customer support

The sample concentrates on work that matters in a product-support role: understanding what the customer was trying to do, checking the published guidance, offering safe steps that can be followed, separating confirmed facts from assumptions, and escalating a reproducible issue with useful evidence. It is a work sample for discussion, not a claim that the author has already supported TensorPass customers.

The project includes a practical intake and escalation model in `SUPPORT_WORKFLOW.md`. It shows how to clarify the customer's goal, collect non-sensitive environment details, reproduce a reported issue without requesting secrets, record expected versus observed behaviour, check documentation and known issues, and escalate a useful case to engineering.

A documentation nuance was added on 28 December 2026: the detailed Security model says restoring the recovery words in a different browser starts with an empty vault because the encrypted vault is stored locally in the browser extension. The related public documentation issue is [#1860](https://github.com/tensorpass/aiconnect/issues/1860), which was already open when this update was prepared. This project does not claim to have opened or fixed that issue.

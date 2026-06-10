# Privacy Policy — Claude Power

**Last updated: June 10, 2026**

## What Claude Power does

Claude Power is a Chrome extension that adds prompt templates, page capture, and conversation export to Claude.ai.

## Data we collect

**We do not collect any personal data.** Claude Power does not have servers, does not send your data anywhere, and does not track your usage.

### What is stored locally on your device

- **Prompt templates** — the names and content of templates you create are stored in `chrome.storage.sync`, which is managed by Chrome and synced across your devices via your Google account. This data never passes through our servers.

### What is processed temporarily and never stored

- **Page content** — when you use Quick Page Capture, the text content of the current webpage is read and injected directly into Claude.ai in your browser. It is not sent to us or stored anywhere.
- **Conversation content** — when you use Export Conversation, the text is read from the Claude.ai page and copied to your clipboard. It is not sent to us or stored anywhere.

## Third-party services

### ExtensionPay
Claude Power uses [ExtensionPay](https://extensionpay.com) to manage Pro subscriptions. When you upgrade, ExtensionPay processes your payment via Stripe. ExtensionPay stores your email address and payment status to verify your subscription. See [ExtensionPay's privacy policy](https://extensionpay.com/privacy) for details.

### Stripe
Payments are processed by Stripe. Claude Power never sees or stores your credit card information. See [Stripe's privacy policy](https://stripe.com/privacy) for details.

## Permissions used

- **storage** — to save your prompt templates locally via `chrome.storage.sync`.
- **tabs / activeTab** — to read the URL of the current tab (to enable page capture and export only on Claude.ai) and to open Claude.ai when capturing a page.
- **scripting** — to inject your template text into Claude's input field and to read conversation content for export.
- **clipboardWrite** — to copy exported conversation Markdown to your clipboard.

## Data sharing

We do not sell, trade, or share your data with any third parties, except as described above (ExtensionPay/Stripe for payment processing).

## Children's privacy

Claude Power is not directed at children under 13. We do not knowingly collect any information from children.

## Changes to this policy

If this policy changes, we will update the "Last updated" date at the top. Continued use of the extension after changes means you accept the updated policy.

## Contact

Questions? Open an issue at: https://github.com/[your-github-username]/claude-power/issues

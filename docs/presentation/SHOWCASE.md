<p align="center"><img src="images/banner-en.png" alt="Hermes Inbox Organizer"></p>

# Hermes Inbox Organizer: showcase

**English** · [Tiếng Việt](SHOWCASE.vi.md) · [Back to README](../../README.md)

Sorts new Gmail into eight labels and lets Hermes draft the replies you owe.

Download: [PowerPoint](hermes-inbox-organizer-en.pptx) · [PDF](hermes-inbox-organizer-en.pdf)

## What changes in your inbox

| Before | With this project |
| --- | --- |
| Newsletters and receipts hide the mail that needs you | Only 1: To Respond and 2: FYI stay in the inbox |
| Answering starts from an empty page | A draft in your tone is waiting in the thread |
| You forget who still owes you a reply | Threads you sent move to 6: Awaiting Reply |

## How it handles your mail

<img src="images/features-en.png" alt="Eight numbered labels; Rules first, model second; Reply drafts; Learns from your edits; Several accounts; Encrypted tokens">

## From new mail to a draft

<img src="images/flow-en.png" alt="Notify → Pull → Classify → Label → Draft">

## What is in the repository

| Part | What it does |
| --- | --- |
| hermes_inbox_organizer/ | The plugin: daemon, classifier, labels, tools, dashboard |
| oauth-callback/ | Static page that shows the OAuth code to paste back |
| deploy/ | Boot hook and dashboard shim |
| docs/ | Google Cloud, OAuth, sync, security and dashboard guides |
| tests/ | Offline tests |

## Four steps to the first label

1. Install the package with pip in the Hermes environment
2. Create the Google Cloud project, OAuth client and Pub/Sub topic
3. Run hermes-inbox-organizer setup, then status
4. Restart Hermes and connect a Gmail account in chat

```bash
pip install "hermes-inbox-organizer[live]"
hermes plugins enable inbox_organizer

# Google Cloud once: docs/google-bootstrap.md (about 10 minutes)
hermes-inbox-organizer setup
hermes-inbox-organizer status

# restart Hermes, then in chat: "connect a Gmail account"
```

## Before you connect a mailbox

- **Mail text reaches a model provider.** Unclear messages go to the classifier endpoint you configure; it can be a local server
- **Publish your OAuth app.** In testing mode Google expires the refresh token after 7 days
- **Owner list is required.** Without it nobody can connect a mailbox, by design

## Deck preview

[<img src="images/deck-en.png" alt="Deck preview">](hermes-inbox-organizer-en.pdf)

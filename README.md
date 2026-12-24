# Gmail reply agent

An n8n workflow that reads incoming Gmail messages, asks Claude to compose a response and sends it in the original thread.

![n8n](https://img.shields.io/badge/n8n-B63046?style=for-the-badge&logo=n8n&logoColor=white) ![Gmail](https://img.shields.io/badge/Gmail-B7352C?style=for-the-badge&logo=gmail&logoColor=white) ![Claude](https://img.shields.io/badge/Claude-995337?style=for-the-badge&logo=anthropic&logoColor=white)

[**Workflow**](./workflow.json) · [**Setup**](#configure-the-workflow) · [**Preview**](./screenshots/workflow.png.jpeg)

![Gmail trigger connected to an AI agent and a Gmail reply action](./screenshots/workflow.png.jpeg)

## How a message moves through the workflow

| Node | Responsibility |
| --- | --- |
| Gmail Trigger | Polls once a minute. The exported trigger has no message filters. |
| AI Agent | Prepares the response using the incoming message and the configured instructions. |
| Anthropic Chat Model | Supplies the language model. The export selects `claude-3-5-haiku-20241022`. |
| Reply to a message | Sends the generated text through Gmail. |

## Configure the workflow

1. Download [workflow.json](./workflow.json) and import it into n8n. Keep it inactive during setup.
2. Connect a test mailbox to both Gmail nodes and select your own Anthropic credential. Choose a model available to your account.
3. Restrict the trigger to a dedicated test label or sender. Exclude automated replies and your own messages to avoid loops.
4. Review the agent instructions and inspect the reply node’s message ID and text mappings.
5. Send a non-sensitive test email from a second mailbox. Run the workflow once and confirm that exactly one reply appears in the same thread.

**Before activation**, check which message fields leave Gmail for model processing. The workflow sends replies automatically, with no manual review step.

Built by [Surya Akhil](https://github.com/Suryaakhilp18).

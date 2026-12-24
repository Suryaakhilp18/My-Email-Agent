# 📧 AI Email Agent using n8n

![n8n](https://img.shields.io/badge/n8n-B63046?style=for-the-badge&logo=n8n&logoColor=white) ![Gmail](https://img.shields.io/badge/Gmail-B7352C?style=for-the-badge&logo=gmail&logoColor=white) ![Claude](https://img.shields.io/badge/Claude-995337?style=for-the-badge&logo=anthropic&logoColor=white)

[![Workflow](https://img.shields.io/badge/Workflow-0F766E?style=for-the-badge&logo=github&logoColor=white)](./workflow.json) [![Preview](https://img.shields.io/badge/Preview-1E3A5F?style=for-the-badge&logo=github&logoColor=white)](./screenshots/workflow.png.jpeg)

An AI-powered Gmail auto-reply workflow built with **n8n** and **Anthropic Claude 3.5 Haiku**. This workflow automatically monitors incoming Gmail messages, understands the sender's intent, and generates natural, professional email replies on behalf of the user.

---

## 🚀 Features

- 📩 Automatically monitors incoming Gmail messages
- 🤖 Uses an AI Agent powered by Anthropic Claude 3.5 Haiku
- 🧠 Understands the intent of incoming emails
- ✍️ Generates personalized, human-like email replies
- 💬 Replies directly within the same Gmail conversation
- ⚡ Fully automated workflow built in n8n
- 🔒 Uses OAuth2 authentication for Gmail

---

## 🖼️ Workflow

![Workflow](screenshots/workflow.png.jpeg)

---

## 🔄 Workflow Overview

```text
Gmail Trigger
        │
        ▼
Anthropic Chat Model
        │
        ▼
AI Agent
        │
        ▼
Reply to Gmail
```

---

## 📋 Prerequisites

Before using this workflow, make sure you have:

- n8n installed (Cloud or Self-hosted)
- Gmail OAuth2 credentials configured
- Anthropic API Key
- A Gmail account with API access enabled

---

## 📥 Installation

1. Clone this repository.

```bash
https://github.com/Suryaakhilp18/My-Email-Agent.git
```

2. Open n8n.

3. Click **Import Workflow**.

4. Select `workflow.json`.

5. Connect your:
   - Gmail OAuth2 credentials
   - Anthropic API credentials

6. Save and activate the workflow.

---

## ⚙️ How It Works

1. Gmail Trigger listens for new emails.
2. The email content is sent to the AI Agent.
3. Claude analyzes the email and determines the sender's intent.
4. A professional, personalized reply is generated.
5. The workflow automatically replies to the original email thread.

---

## 📁 Project Structure

```text
My-Email-Agent/
│
├── workflow.json
├── README.md
├── .gitignore
└── screenshots/
    └── workflow.png
```

---

## 🛠️ Technologies Used

- n8n
- Anthropic Claude 3.5 Haiku
- Gmail API
- OAuth2 Authentication

---

## 🔒 Security

This repository does **not** contain API keys, OAuth tokens, or credentials.

After importing the workflow into n8n, configure your own:

- Gmail OAuth2 credentials
- Anthropic API Key

## 📌 Notes

- This repository does **not** include API keys or credentials.
- After importing the workflow, configure your own Gmail and Anthropic credentials in n8n.
- The workflow is designed for educational purposes and personal automation.

---

## 👨‍💻 Author

**Surya Akhil**

- B.Tech Computer Science Engineering Student
- Passionate about AI, Automation, Python, and Intelligent Workflows
- Exploring n8n, LLMs, and AI-powered automation

## ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub.
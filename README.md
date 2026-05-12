# 🤖 AI Email Agent — n8n Workflow

An intelligent email automation agent built with **n8n**, **Google Gemini AI**, and **Gmail**. This agent can draft and send professional work emails autonomously based on natural language instructions from the user.

---

## 📌 Project Overview

This workflow demonstrates how to build a practical AI Agent that:
- Understands natural language chat input
- Looks up contact information from a Google Sheets database
- Drafts professional emails tailored to the user's intent
- Sends emails directly via Gmail — all without manual intervention

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| [n8n](https://n8n.io/) | Workflow automation platform |
| Google Gemini (PaLM API) | AI language model powering the agent |
| Gmail OAuth2 | Sending emails on behalf of the user |
| Google Sheets | Contact database (names, emails, job titles) |
| n8n Memory Buffer | Maintains conversation context across messages |

---

## 🔄 Workflow Architecture

```
[Chat Trigger]
      │
      ▼
 [AI Agent] ──── [Google Gemini Model]
      │       ──── [Simple Memory]
      │       ──── [Google Sheets Tool]  ← looks up contacts
      │       ──── [Gmail Tool]          ← sends emails
      │
      ▼
 [Edit Fields] → outputs final result
```

---

## ✨ Features

- **Natural language input** — just tell the agent who to email and why
- **Contact lookup** — automatically retrieves recipient info from Google Sheets
- **Smart email drafting** — generates clear, professional emails with proper structure
- **Tone matching** — adapts tone based on user intent (formal, persuasive, polite)
- **Autonomous sending** — sends the email directly via Gmail
- **Conversation memory** — remembers context across multiple messages in a session

---

## 🚀 How to Use

### 1. Import the Workflow
- Download `AI_Agent_workflow.json`
- Open your n8n instance
- Go to **Workflows → Import** → upload the JSON file

### 2. Set Up Credentials
You will need to connect the following accounts:

| Credential | How to set up |
|------------|--------------|
| **Google Gemini API** | Get API key from [Google AI Studio](https://aistudio.google.com/) |
| **Gmail OAuth2** | Connect via n8n credential manager |
| **Google Sheets OAuth2** | Connect via n8n credential manager |

### 3. Prepare Your Google Sheet
Create a Google Sheet with contact info and update the Sheet ID in the **Google Sheets** node:

| Name | Email | Job Title | Company |
|------|-------|-----------|---------|
| John Doe | john@example.com | Manager | Acme Corp |

### 4. Activate & Test
- Click **Activate** to enable the workflow
- Open the **Chat** interface
- Try: *"Send an email to John about the project update meeting next Monday"*

---

## 💬 Example Prompts

```
"Send a follow-up email to Sarah about the proposal we discussed"
"Email the team about tomorrow's standup being cancelled"
"Write a formal email to the client about project delays"
```

---

## 📁 Repository Structure

```
├── AI_Agent_workflow.json   # n8n workflow file (import this)
└── README.md                # Project documentation
```

---

## 🧠 What I Learned

- Building AI Agents with tool integrations in n8n
- Connecting LLMs (Google Gemini) to real-world services
- Using `$fromAI()` for dynamic field mapping in tool nodes
- Debugging node connections and tool registration in n8n
- Designing agentic workflows with memory and multi-tool support

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

## 🙋‍♂️ Author

Built as part of a hands-on AI automation learning journey.  
Feel free to fork, improve, and use this as a starting point for your own AI agents!

> ⭐ If you found this helpful, give the repo a star!

<p align="center">
  <img src="assets/banner.svg" alt="N8N Workflows" width="100%">
</p>

**English** | [Português](README.pt-BR.md)

---

## About

n8n automation projects of mine, running in production. They use AI agents, WhatsApp (Evolution API), Google Sheets and Calendar, and PMS webhooks.

Every workflow was sanitized before being stored here: credentials, API keys, internal IDs, domains and any real personal or financial data were removed and replaced with placeholders. The business logic and architecture are the ones used in production.

---

## Projects

| Project | Description | Stack |
|---|---|---|
| [Agente de IA de Atendimento](atendimento) | AI agent that handles the first contact with customers of a car repair shop over WhatsApp, with conversation memory and a team notification | n8n, OpenAI, Redis, Evolution API |
| [Automação de Limpeza](limpeza) | Scheduled workflow that tells each cleaning team, over WhatsApp, about the next day's tasks | n8n, Google Sheets, Evolution API |
| [Automação de Reservas](reservas) | Listens to PMS (Stays) webhooks and keeps the control sheet, Google Calendar and guest messages in sync | n8n, Google Sheets, Google Calendar, Evolution API |
| [Automação de Onboarding](onboarding) | Receives the guest onboarding form, stores it, updates the calendar and warns the building front desk on same-day check-ins | n8n, Google Sheets, Google Calendar, Evolution API |

---

## How to use

Each project folder has the exported workflow (`.json`) and its own README. To try one:

1. In n8n, choose **Import from File** and select the `.json` of the project.
2. Set up your own credentials in the marked nodes.
3. Replace the placeholders (`SUA-PLANILHA-ID-AQUI`, `seu-dominio-evolution.com` and similar) with your values.

---

## Structure

```
n8n-workflows/
|-- atendimento/
|-- limpeza/
|-- onboarding/
|-- reservas/
|-- README.md
`-- README.pt-BR.md
```

---

## Contact

Pedro Vignoli, student of Technology in Artificial Intelligence. Main interests: AI, automation and data.

- LinkedIn: [linkedin.com/in/pedro-vignoli-977999427](https://linkedin.com/in/pedro-vignoli-977999427)
- E-mail: pedro.code@outlook.pt

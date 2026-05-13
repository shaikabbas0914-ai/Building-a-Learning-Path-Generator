# 📚 Learning Path Generator AI Agent


![n8n](https://img.shields.io/badge/n8n-Workflow%20Automation-orange?style=for-the-badge&logo=n8n)
![Gemini](https://img.shields.io/badge/Google-Gemini%202.0-blue?style=for-the-badge&logo=google)
![SerpAPI](https://img.shields.io/badge/SerpAPI-Web%20Research-green?style=for-the-badge)
![Google Docs](https://img.shields.io/badge/Google%20Docs-Documentation-blue?style=for-the-badge&logo=googledocs)
![Google Calendar](https://img.shields.io/badge/Google%20Calendar-Scheduling-red?style=for-the-badge&logo=googlecalendar)

### 🚀 AI-Powered Personalized Learning Roadmap Generator

Generate • Research • Document • Schedule Learning Plans Automatically

</div>

---

# 📌 Project Overview

This project is an AI-powered workflow built using :contentReference[oaicite:0]{index=0} that automatically creates personalized learning roadmaps.

Instead of manually:
- Planning study schedules
- Searching for resources
- Organizing documentation
- Scheduling learning sessions

the AI Agent automates the entire workflow.

The user simply provides a prompt like:

```text
Create a 7-day learning plan for React starting next Monday
```

The workflow then automatically:

✅ Creates a structured curriculum  
✅ Researches learning resources  
✅ Generates a Google Document  
✅ Schedules study sessions in Google Calendar  

---

# 🧠 Features

✨ AI-generated learning curriculum  
✨ Day-wise roadmap generation  
✨ Automatic web research using SerpAPI  
✨ Google Docs integration  
✨ Google Calendar scheduling  
✨ Custom start date support  
✨ Beginner-to-advanced progression  
✨ Fully automated workflow using AI Agents  

---

# 🛠️ Tech Stack

| Component | Technology |
|------------|------------|
| 🔄 Workflow Automation | n8n |
| 🤖 AI Model | Google Gemini (gemini-2.0-flash) |
| 🌐 Web Research | SerpAPI |
| 📄 Documentation | Google Docs API |
| 📅 Scheduling | Google Calendar API |
| 🔗 API Integration | HTTP Request Node |

---

# 🏗️ Workflow Architecture

```text
Chat Trigger
      ↓
AI Agent
 ├── Gemini Chat Model
 ├── HTTP Request (SerpAPI)
 ├── Google Docs (Create Document)
 ├── Google Docs (Update Document)
 └── Google Calendar (Create Event)
```

---

# ⚙️ Workflow Explanation

# 1️⃣ Chat Trigger

The workflow starts using a **Chat Trigger Node**.

## Purpose

Allows users to interact with the AI Agent by providing a learning goal.

## Example Input

```text
Create a 5-day learning plan for Python starting tomorrow
```

---

# 2️⃣ AI Agent

The AI Agent acts as the central brain of the workflow.

## Responsibilities

✅ Understands user learning goals  
✅ Creates structured curriculum  
✅ Determines topic progression  
✅ Coordinates connected tools  
✅ Automates decision-making  

## Model Used

- Google Gemini Chat Model (`gemini-2.0-flash`)

---

# 3️⃣ SerpAPI Integration

The workflow uses SerpAPI for automated web research.

## Research Capabilities

🔍 Searches YouTube tutorials  
🔍 Finds blogs and articles  
🔍 Retrieves official documentation  
🔍 Collects structured learning resources  

## Current Limitation

⚠️ The native SerpAPI Tool node in n8n may occasionally fail.

## Workaround

Use:
- HTTP Request Node
- Imported SerpAPI cURL requests

---

# 📄 Google Docs Integration

The workflow automatically generates a Google Document containing the complete learning roadmap.

## Actions Performed

### ✅ Create Document

Creates a new Google Doc automatically.

### ✅ Update Document

Adds:
- Day-wise topics
- Learning objectives
- Resource links
- Study recommendations

## Example Document Title

```text
7-Day React Learning Path
```

---

# 📅 Google Calendar Integration

The workflow automatically schedules study sessions into Google Calendar.

## Features

✅ Creates one event per learning day  
✅ Automatically calculates dates  
✅ Supports:
- Starting tomorrow
- Starting next Monday
- Custom dates

---

# 🔐 Google OAuth Setup

Before running the workflow, configure Google APIs.

## Required APIs

Enable the following APIs in Google Cloud Console:

✅ Google Docs API  
✅ Google Drive API  
✅ Google Calendar API  

---

# ⚙️ OAuth Setup Steps

1️⃣ Create a Google Cloud Project  
2️⃣ Enable required APIs  
3️⃣ Configure OAuth Consent Screen  
4️⃣ Create OAuth 2.0 Credentials  
5️⃣ Add credentials inside n8n  

---

# 🤖 AI Agent System Prompt

The AI Agent follows structured instructions to generate the learning plan.

---

## STEP 1 — Plan Curriculum

- Beginner → Advanced progression
- Day-wise topic breakdown

---

## STEP 2 — Determine Start Date

Supports:
- Tomorrow
- Next Monday
- Custom dates

Default:
- Current date

---

## STEP 3 — Research Resources

Uses SerpAPI to collect:
- Tutorials
- Documentation
- Articles
- Videos

---

## STEP 4 — Generate Google Doc

Creates and updates the Google Document with:
- Curriculum
- Learning objectives
- Resources
- Practice recommendations

---

## STEP 5 — Schedule Calendar Events

Automatically creates daily study events.

---

# 📂 Example Use Case

## User Prompt

```text
Create a 10-day learning plan for Machine Learning starting next Monday
```

---

# 📄 Workflow Output

## Google Doc Includes

✅ Daily topics  
✅ Recommended resources  
✅ Practice tasks  
✅ Learning roadmap  

---

## Google Calendar Includes

✅ 10 scheduled study sessions  
✅ Automatically assigned dates  

---

# 🧩 n8n Nodes Used

| Node | Purpose |
|------|----------|
| Chat Trigger | User Interaction |
| AI Agent | Workflow Orchestration |
| Gemini Chat Model | AI Reasoning |
| HTTP Request | SerpAPI Integration |
| Google Docs | Create/Update Documents |
| Google Calendar | Schedule Events |

---

# 📈 Benefits of This Workflow

🚀 Saves planning time  
🚀 Automates repetitive tasks  
🚀 Creates structured learning journeys  
🚀 Keeps study schedules organized  
🚀 Enhances productivity with AI automation  

---

# 🔮 Future Improvements

✅ Email notifications  
✅ Progress tracking  
✅ Automatic quiz generation  
✅ Notion integration  
✅ Multilingual learning plans  
✅ PDF export support  
✅ Personalized revision schedules  

---

# 🧪 Sample Prompt Ideas

```text
Create a 14-day learning path for Data Structures
```

```text
Create a beginner-friendly AI roadmap starting tomorrow
```

```text
Plan a 30-day Full Stack Development learning schedule
```

---

# 📚 Learning Outcomes

By building this project, you will learn:

✅ AI Agent orchestration in n8n  
✅ Google Gemini integration  
✅ API integrations using HTTP Request Nodes  
✅ Google Docs automation  
✅ Google Calendar automation  
✅ Prompt engineering for AI workflows  
✅ Workflow automation design  

---

# 🖼️ Workflow Flow Diagram

```text
User Prompt
     ↓
Chat Trigger
     ↓
AI Agent (Gemini)
     ↓
Research Resources (SerpAPI)
     ↓
Generate Learning Curriculum
     ↓
Create Google Document
     ↓
Schedule Calendar Events
     ↓
Final Learning Roadmap
```

---

# 🚀 Installation & Setup

## Step 1 — Install n8n

```bash
npm install n8n -g
```

---

## Step 2 — Start n8n

```bash
n8n start
```

---

## Step 3 — Configure Credentials

Add:
- Google OAuth Credentials
- Gemini API Key
- SerpAPI Key

---

## Step 4 — Import Workflow

Import:
```text
workflow.json
```

inside n8n.

---

# 📸 Applications

🎓 Personalized Learning Systems  
🏫 Educational Automation  
📚 AI Study Assistants  
🧠 Smart Learning Platforms  
📅 Productivity Automation  
🤖 AI Workflow Automation  

---

# ⚠️ Limitations

⚠️ Requires Google OAuth setup  
⚠️ SerpAPI free tier limitations  
⚠️ AI-generated resources may require verification  
⚠️ Calendar scheduling depends on timezone configuration  

---

# 👨‍💻 Author

Developed with ❤️ using n8n, Gemini AI, Google APIs, and Workflow Automation

---

# 🌟 Show Your Support

If you like this project:

⭐ Star the repository  
🍴 Fork the project  
📢 Share with others  

---

# 📚 Useful Resources

- [n8n Official Website](https://n8n.io?utm_source=chatgpt.com)
- [Google Gemini API Documentation](https://ai.google.dev?utm_source=chatgpt.com)
- [SerpAPI Official Website](https://serpapi.com?utm_source=chatgpt.com)
- [Google Docs API Documentation](https://developers.google.com/docs/api?utm_source=chatgpt.com)
- [Google Calendar API Documentation](https://developers.google.com/calendar/api?utm_source=chatgpt.com)

---

# 🚀 AI + Automation + Learning = Smart Education Systems

</div>

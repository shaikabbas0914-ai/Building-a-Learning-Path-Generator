📚 Learning Path Generator AI Agent
An AI-powered workflow built with n8n that automatically creates a personalized learning roadmap, researches resources, generates a Google Doc, and schedules learning sessions in Google Calendar.

🚀 Project Overview
This workflow automates the entire process of planning a learning journey.
Instead of manually organizing topics, searching for resources, and scheduling study sessions, the AI Agent handles everything automatically.
The user simply provides a learning goal like:

“Create a 7-day learning plan for React starting next Monday”

The workflow then:


Creates a structured day-wise curriculum


Finds learning resources from the web


Generates a Google Document with the complete roadmap


Schedules learning sessions in Google Calendar



🧠 Features
✅ AI-generated learning curriculum
✅ Day-wise roadmap creation
✅ Automatic web research using SerpAPI
✅ Google Docs integration for documentation
✅ Google Calendar event scheduling
✅ Supports custom start dates
✅ Beginner-to-advanced topic progression

🛠️ Tech Stack
ComponentTechnologyWorkflow Automationn8nAI ModelGoogle Gemini (gemini-2.0-flash)Web ResearchSerpAPIDocumentationGoogle Docs APISchedulingGoogle Calendar API

📌 Workflow Architecture
Chat Trigger      ↓AI Agent ├── Gemini Chat Model ├── HTTP Request (SerpAPI) ├── Google Docs (Create Document) ├── Google Docs (Update Document) └── Google Calendar (Create Event)

⚙️ Workflow Explanation
1️⃣ Chat Trigger
The workflow starts with a Chat Trigger node.
Purpose
Allows users to interact with the AI Agent by providing a learning goal.
Example Input
Create a 5-day learning plan for Python starting tomorrow

2️⃣ AI Agent
The AI Agent is the core brain of the workflow.
Responsibilities


Understands the user's learning goal


Creates a structured curriculum


Decides topic progression


Coordinates all connected tools


Model Used
Google Gemini Chat Model (gemini-2.0-flash)

3️⃣ SerpAPI Integration
The workflow uses SerpAPI to search the internet for learning resources.
Research Capabilities


Finds YouTube tutorials


Searches blogs and articles


Retrieves documentation links


Provides structured search results


Current Limitation
The native SerpAPI Tool node in n8n may fail due to existing issues.
Workaround
Use the HTTP Request Node with imported SerpAPI cURL requests.

📄 Google Docs Integration
The workflow automatically creates a Google Document containing the generated learning roadmap.
Actions Performed
Create Document
Creates a new Google Doc.
Update Document
Adds:


Day-wise topics


Learning objectives


Resource links


Study recommendations


Example Document Title
7-Day React Learning Path

📅 Google Calendar Integration
The workflow schedules learning sessions directly into Google Calendar.
Features


Creates one event per learning day


Automatically calculates dates


Supports:


Starting tomorrow


Starting next Monday


Custom dates





🔐 Google OAuth Setup
Before running the workflow, configure Google APIs.
Required APIs
Enable the following APIs in Google Cloud Console:


Google Docs API


Google Drive API


Google Calendar API


OAuth Setup Steps


Create a new Google Cloud Project


Enable required APIs


Configure OAuth Consent Screen


Create OAuth 2.0 Credentials


Add credentials inside n8n



🤖 AI Agent System Prompt
The AI Agent follows structured instructions to generate the learning plan.
Main Responsibilities
STEP 1: Plan Curriculum


Beginner → Advanced progression


Day-wise breakdown


STEP 2: Determine Start Date


Tomorrow


Next Monday


Custom date


Default to current date


STEP 3: Research Resources
Uses SerpAPI to collect learning materials.
STEP 4: Generate Google Doc
Creates and updates the document with complete learning content.
STEP 5: Schedule Calendar Events
Creates daily study events automatically.

📂 Example Use Case
User Prompt
Create a 10-day learning plan for Machine Learning starting next Monday
Workflow Output
Google Doc Includes


Daily topics


Recommended resources


Practice tasks


Learning roadmap


Google Calendar Includes


10 scheduled study sessions


Automatically assigned dates



🧩 n8n Nodes Used
NodePurposeChat TriggerUser interactionAI AgentWorkflow orchestrationGoogle Gemini Chat ModelAI reasoningHTTP RequestSerpAPI integrationGoogle DocsCreate/update documentsGoogle CalendarSchedule events

📈 Benefits of This Workflow


Saves planning time


Automates repetitive tasks


Creates structured learning journeys


Keeps study schedules organized


Enhances productivity with AI automation



🔮 Future Improvements


Add email notifications


Include progress tracking


Generate quizzes automatically


Add Notion integration


Support multilingual learning plans



🧪 Sample Prompt Ideas
Create a 14-day learning path for Data Structures
Create a beginner-friendly AI roadmap starting tomorrow
Plan a 30-day Full Stack Development learning schedule

📚 Learning Outcomes
By building this project, you will learn:


AI Agent orchestration in n8n


Google Gemini integration


API integrations using HTTP Request nodes


Google Docs automation


Google Calendar automation


Prompt engineering for AI workflows



🏁 Conclusion
This project demonstrates how AI Agents can automate personalized education planning using modern AI models, APIs, and workflow automation tools.
The Learning Path Generator transforms a simple learning goal into a complete actionable roadmap with resources, documentation, and scheduled learning sessions — fully automated using n8n.
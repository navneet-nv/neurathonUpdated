# Event Logistics Swarm

**Six AI agents that help run a live event.** Tell it "the keynote is running 20 minutes late" and it works out the new schedule, writes the announcement and drafts an email to everyone affected. Drafts are sent only after a person approves them.

`Python` `FastAPI` `LangGraph` `LangChain` `GPT-4o` `MongoDB` `React 19` `Vite` `Tailwind CSS`

## The agents

| Agent | What it does |
| :-- | :-- |
| **Content** | Writes social posts, announcements and summaries |
| **Scheduler** | Delays or cancels sessions and resolves room clashes |
| **Email** | Drafts personal emails from each participant's own schedule |
| **Budget** | Tracks expenses, flags overruns and suggests where to move money |
| **Logistics** | Tracks equipment, vendors and room readiness |
| **Q&A** | Answers participants' questions about the event |

## How it works

There are two ways to run the agents.

**Chat.** You write what happened in plain language. GPT-4o reads it together with the event's saved schedule, participants and recent changes, decides which agents are needed, and runs them.

**Swarm.** A fixed LangGraph pipeline. The email agent runs only if the schedule really has a clash:

```mermaid
flowchart LR
    A([Event details]) --> B[Content agent]
    B --> C[Scheduler agent]
    C --> D{Clash found?}
    D -->|yes| E[Email agent]
    D -->|no| F([Done])
    E --> F
```

Events, chat history and what the agents produce are saved in MongoDB.

## Run it

You need Python 3.10+, Node 20.19+, MongoDB and an [OpenAI API key](https://platform.openai.com).

```sh
git clone https://github.com/navneet-nv/neurathonUpdated.git
cd neurathonUpdated
```

**Backend**

```sh
cd backend
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Create `backend/.env`:

```env
OPENAI_API_KEY=your_key
MONGODB_URI=mongodb://localhost:27017
MONGODB_DB=event_swarm

# Only needed to send emails
GMAIL_USER=you@gmail.com
GMAIL_APP_PASSWORD=your_app_password
```

```sh
uvicorn main:app --reload --port 8000
```

**Frontend**, in a second terminal:

```sh
cd frontend
npm install
npm run dev
```

Open http://localhost:5173.

**No event data?** `backend/sample_data` has a sample schedule, participants and sponsors to try it with.

---

Made by [Navneet Kumar Yadav](https://github.com/navneet-nv)

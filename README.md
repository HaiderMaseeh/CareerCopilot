# CareerCopilot

An AI career assistant: upload a resume, see your skill gaps, get a learning path, or practise a mock interview.

**[Live demo](https://career-copilot-five-red.vercel.app)** (the first request may be slow while the server wakes)

## Features

- **Resume analysis:** extracts skills and projects from a PDF and compares them with a target role.
- **Learning path:** asks self-assessment questions, then builds a roadmap for the gaps.
- **Mock interview:** 10 adaptive questions with scoring and a final report.

## Evaluation

| What was tested | Result | Test set |
|---|---|---|
| Skill-extraction F1 | **87.5% → 99.3%** | 16 synthetic resumes |
| Interview answers scored in the expected range | **32/32** | 8 questions × 4 answer types, including prompt injection |

Evals showed that skills mentioned only in project descriptions were being missed. One prompt change fixed this.

The synthetic resumes are short and clean, so expect lower accuracy on real ones. `backend/eval.py` holds additional LangSmith evals for skill hallucination and interview scoring.

## Observability

LLM calls are traced with LangSmith. Set the two `HIDE` variables below to keep resume content out of traces.

## Tech stack

Python, FastAPI, Groq, LangSmith, HTML/CSS/JavaScript, Render (backend), Vercel (frontend).

`backend/graph.py` models the same flows as a LangGraph state graph. The web API currently calls the functions directly.

## Run locally

```bash
git clone https://github.com/HaiderMaseeh/CareerCopilot.git
cd CareerCopilot
python3 -m venv venv && source venv/bin/activate
pip install -r backend/requirements.txt
```

Create a `.env` file in the project root:

```
Resume_parser=your_groq_key
Skill_Analyzer=your_groq_key
learning_path=your_groq_key
Interview_agent=your_groq_key

# optional tracing
LANGSMITH_TRACING=true
LANGSMITH_API_KEY=your_langsmith_key
LANGSMITH_PROJECT=career-copilot
LANGSMITH_HIDE_INPUTS=true
LANGSMITH_HIDE_OUTPUTS=true
# set LANGSMITH_ENDPOINT if your account is not in the default US region
```

Start the backend:

```bash
cd backend
python -m uvicorn api:app --reload
```

For the frontend, set `const API` in `frontend/index.html` to `http://localhost:8000`, then run `python3 -m http.server 5500` inside `frontend`.

![LangGraph flow](careercopilot_graph.png)

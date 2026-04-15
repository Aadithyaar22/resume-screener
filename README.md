# AI Resume Screening System with LangSmith Tracing
**Innomatics Research Labs — Data Science Internship (Feb 2026)**

> LangChain · Groq (LLaMA 3) · LangSmith · Python

---

## Project Structure

```
resume_screener/
├── prompts/
│   ├── __init__.py
│   └── templates.py        ← All 4 PromptTemplates
├── chains/
│   ├── __init__.py
│   └── pipeline.py         ← LCEL pipeline (build + run)
├── data/
│   └── resumes.py          ← 3 sample resumes + job description
├── main.py                 ← Entry point (run this)
├── resume_screening.ipynb  ← Jupyter Notebook version
├── requirements.txt
└── .env.example            ← Copy to .env and fill keys
```

---

## A-Z Setup & Run Guide

### Step 1 — Get Your API Keys

**Groq API Key (free)**
1. Go to [https://console.groq.com/keys](https://console.groq.com/keys)
2. Sign up / log in → click **"Create API Key"**
3. Copy the key (starts with `gsk_...`)

**LangSmith API Key (free)**
1. Go to [https://smith.langchain.com](https://smith.langchain.com)
2. Sign up → Settings → **"Create API Key"**
3. Copy the key (starts with `lsv2_...`)

---

### Step 2 — Clone / Download the Project

```bash
# If using git
git clone https://github.com/YOUR_USERNAME/resume-screener.git
cd resume-screener

# Or just unzip the downloaded folder and cd into it
cd resume_screener
```

---

### Step 3 — Create a Virtual Environment

```bash
# Create venv
python -m venv venv

# Activate it
# Windows:
venv\Scripts\activate
# Mac/Linux:
source venv/bin/activate
```

---

### Step 4 — Install Dependencies

```bash
pip install -r requirements.txt
```

---

### Step 5 — Configure Environment Variables

```bash
# Copy the example file
cp .env.example .env
```

Open `.env` and fill in your keys:

```env
GROQ_API_KEY=gsk_your_actual_groq_key_here
LANGCHAIN_API_KEY=lsv2_your_actual_langsmith_key_here
LANGCHAIN_TRACING_V2=true
LANGCHAIN_PROJECT=resume-screener
LANGCHAIN_ENDPOINT=https://api.smith.langchain.com
```

---

### Step 6A — Run via Python Script

```bash
python main.py
```

Expected output:
```
==========================================================
  AI RESUME SCREENING SYSTEM
  Powered by: Groq (LLaMA 3) + LangChain + LangSmith
==========================================================
  LangSmith Project : resume-screener
  Tracing Enabled   : true

⚙️   Initialising Groq LLM pipeline...
    Pipeline ready ✓

============================================================
  Processing: Strong Candidate
============================================================
  [1/4] Extracting skills...
  [2/4] Matching against job description...
  [3/4] Computing score...
  [4/4] Generating explanation...
...

SCREENING SUMMARY
──────────────────────────────────────────────────────────
  Arjun Mehta          88/100  Strong     Proceed to interview
  Priya Sharma         57/100  Average    Hold for further review
  Rahul Verma          12/100  Weak       Reject
```

---

### Step 6B — Run via Jupyter Notebook

```bash
jupyter notebook resume_screening.ipynb
```

Then run all cells in order (Kernel → Restart & Run All).

---

### Step 7 — View LangSmith Traces

1. Go to [https://smith.langchain.com](https://smith.langchain.com)
2. Open project **resume-screener**
3. You'll see **3 runs** (Strong, Average, Weak)
4. Click any run → see all 4 pipeline steps as child spans:
   - `skill_extraction_prompt`
   - `matching_prompt`
   - `scoring_prompt`
   - `explanation_prompt`
5. Each span shows: input, output, latency, token usage

---

## Pipeline Architecture

```
Resume Text
    │
    ▼
┌─────────────────────────┐
│  Step 1: Skill Extract  │  ← PromptTemplate + Groq LLM
│  (skills, tools, exp.)  │
└─────────────────────────┘
    │  JSON
    ▼
┌─────────────────────────┐
│  Step 2: Match Logic    │  ← Compare vs. Job Description
│  (matched / missing)    │
└─────────────────────────┘
    │  JSON
    ▼
┌─────────────────────────┐
│  Step 3: Score (0–100)  │  ← Weighted rubric
│  (breakdown + rating)   │
└─────────────────────────┘
    │  JSON
    ▼
┌─────────────────────────┐
│  Step 4: Explanation    │  ← Few-shot prompting
│  (strengths/weaknesses) │
└─────────────────────────┘
    │
    ▼
LangSmith Trace Dashboard
```

---

## Evaluation Criteria Coverage

| Criterion | Implementation |
|---|---|
| Pipeline Design (20%) | 4-step LCEL pipeline, modular structure |
| LangChain Implementation (20%) | PromptTemplate, LCEL `|` operator, `.invoke()` |
| Scoring & Logic (15%) | Weighted rubric, JSON breakdown |
| Explainability (15%) | Few-shot explanation with strengths/weaknesses |
| LangSmith Tracing (15%) | `LANGCHAIN_TRACING_V2=true`, tags, 3+ runs |
| Code Quality (10%) | Modular, commented, prompts/chains/main.py |
| Bonus (5%) | Few-shot prompting ✓, JSON output ✓, LangSmith tags ✓ |

---

## LinkedIn Post Template

```
🚀 Just completed the AI Resume Screening System project at Innomatics Research Labs!

Built a production-grade LLM pipeline using:
✅ LangChain LCEL (PromptTemplate + .invoke())
✅ Groq API (LLaMA 3 — blazing fast inference)
✅ LangSmith for tracing & debugging
✅ 4-step pipeline: Extract → Match → Score → Explain

The system evaluates resumes against a job description and produces:
📊 A fit score (0–100) with weighted breakdown
💬 Explainable AI output with strengths & gaps
📋 Hiring recommendation (Proceed / Hold / Reject)

Key learnings:
🔹 Modular LangChain pipeline design (prompts/, chains/, main.py)
🔹 Prompt engineering to avoid hallucination
🔹 Few-shot prompting for structured outputs
🔹 LangSmith for monitoring LLM runs end-to-end

GitHub: [your-link] | #LangChain #GenAI #LLM #DataScience #Innomatics
```

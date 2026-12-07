# 🧪 Bayesian Experiment Designer

> **Stop guessing which experiment to run next. Let Bayesian statistics tell you.**

Bayesian Experiment Designer is a practice-grade, open-source tool that helps researchers, data scientists, and students decide **which experiment to run next**. Instead of blindly trying experiments one by one, this tool uses **Bayesian Experimental Design (BED)** and **Expected Information Gain (EIG)** to rank candidate experiments by how much each one is expected to reduce uncertainty.

The system integrates **Google Gemini AI** to explain in plain English *why* a particular experiment is the most informative one, making advanced statistics accessible to everyone.

---

## 🎯 The Problem It Solves

Imagine you are a scientist or an ML engineer with:
* 🧬 **50 possible chemical compounds** (or hyperparameters) to test.
* 💰 **Budget for only 5 experiments**.
* ❓ **No idea which 5 to pick**.

Most people pick experiments **randomly or greedily** — wasting budget and time. 

**This tool picks the experiments that will teach you the most** — using Expected Information Gain, so every experiment counts.

---

## ✨ Features

- 🧠 **Bayesian Experimental Design engine** — ranks experiments by Expected Information Gain.
- 📊 **Gaussian Process surrogate model** — models uncertainty over the experiment space.
- 🎯 **Multiple acquisition functions** — EIG, UCB (Upper Confidence Bound), Expected Improvement.
- 🏆 **Top-N experiment suggestions** — ranked by informativeness with EIG scores.
- 📈 **Beautiful visualizations** — GP posterior, acquisition heatmap, convergence curves.
- 🤖 **AI explanations (Gemini)** — plain-English reasoning for every suggestion.
- 🧪 **Simulation mode** — try the whole loop on benchmark functions with no real lab needed.
- 📝 **Observation logging** — enter real results → Bayesian loop updates → new suggestions.
- 💾 **SQLite persistence** — projects, experiments, observations, explanations all saved.
- 🖥️ **CPU-only** — no GPU required, runs on any laptop.
- 🎨 **Modern React UI** — Tailwind CSS + shadcn/ui + Recharts, fully responsive.

---

## 🛠️ Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend** | React (Vite), Tailwind CSS, shadcn/ui, Recharts, Axios |
| **Backend** | Python, FastAPI, SQLAlchemy, Pydantic |
| **Bayesian Core** | scikit-learn (GaussianProcessRegressor), numpy, scipy |
| **AI Layer** | Google Gemini API (`google-generativeai`) |
| **Database** | SQLite (Practice Grade) |
| **Testing** | pytest (backend), Vitest (frontend) |

---

## 🧭 How It Works (The Workflow)

1. **Define your experiment space** — Set parameters, bounds, and budget.
2. **Let the Bayesian engine rank** — The Gaussian Process computes EIG for every candidate.
3. **Run the top experiment** — The tool tells you which one is most informative.
4. **Log the result** — The Bayesian loop updates → a new suggestion appears → repeat.
5. **Get AI Insights** — Ask Gemini to explain the math in simple words.

---

## 📁 Project Structure

```text
bayesian-experiment-designer/
├── backend/               # FastAPI Python Backend
│   ├── app/               # Main application code (routers, models, schemas)
│   ├── database/          # SQLite DB and SQL migrations
│   ├── tests/             # Pytest files
│   └── requirements.txt   # Python dependencies
├── frontend/              # React (Vite) Frontend
│   ├── src/               # React components, pages, hooks, context
│   ├── public/            # Static assets (images, icons)
│   └── package.json       # Node dependencies
├── docs/                  # Documentation (architecture, theory, API)
└── scripts/               # Setup and run scripts

git clone https://github.com/vishaka2121/bayesian-experiment-designer.git
cd bayesian-experiment-designer


cd backend
python -m venv venv
# Activate virtual environment (Windows)
venv\Scripts\activate
# (For Mac/Linux: source venv/bin/activate)

pip install -r requirements.txt
python database/init_db.py
uvicorn app.main:app --reload


cd frontend
npm install
npm run dev
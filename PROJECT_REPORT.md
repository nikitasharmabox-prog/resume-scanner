# Project Report: ResumeScanner AI

**Project Name:** ResumeScanner AI — HR Recruiter Portal & Resume Screening Assistant  
**Repository:** `resume-scanner`  
**Primary Stack:** Python 3.11, Streamlit, Groq Cloud (`openai/gpt-oss-120b`), scikit-learn, Tesseract OCR, Altair, SQLite3  
**Total Core Codebase:** 2,453 lines of Python across 3 modules (`app.py`, `db.py`, `ai_helper.py`)

---

## 1. Executive Summary

**ResumeScanner AI** is an end-to-end Applicant Tracking System (ATS) and AI-assisted recruitment platform built with Streamlit. It combines deterministic NLP matching (`scikit-learn` TF-IDF cosine similarity and skill-overlap scoring) with Large Language Model (LLM) capabilities via the Groq API (`openai/gpt-oss-120b`) and optical character recognition (`pytesseract` + `pdf2image`) to streamline the hiring lifecycle.

The platform provides HR recruiters with:
1. **Persistent Recruiter Portal Authentication** (with one-click demo access and URL-synchronized sessions).
2. **Real-Time Recruitment Analytics Dashboard** featuring KPI cards and interactive Altair visualizations.
3. **Job Description (JD) & Candidate Scoring Suite** supporting AI-authored JDs, multi-format resume ingestion (digital PDF, scanned PDF, PNG/JPG, plain text), structured JSON profile extraction, and composite match scoring.
4. **Interactive 6-Stage Kanban Candidate Board** with live filtering, stage drill-down, and recruiter notes.
5. **Context-Aware AI Recruiter Chat Assistant** grounded in the live SQLite database.

---

## 2. Repository Structure & Metrics

| File / Directory | Lines | Role & Responsibility |
| --- | ---: | --- |
| `app.py` | 1,481 | Main Streamlit application: custom dark-mode CSS responsive grid engine, session management, login UI, sidebar, Dashboard, Jobs/JD Management, Kanban Board, and AI Chat. |
| `db.py` | 637 | SQLite3 persistence layer (`candidates.db`), schema initialization & backward-compatible migrations, demo data seeding, CRUD operations, dashboard aggregations, and session tokens. |
| `ai_helper.py` | 335 | AI, NLP, and OCR engine: cross-platform Tesseract auto-detection, PDF/image text extraction, Groq LLM JD generation, JSON resume parsing, hybrid JD scoring, and HR chat. |
| `README.md` | 148 | User-facing setup, feature documentation, and architecture overview. |
| `.streamlit/config.toml` | 13 | Dark theme configuration (`#0b0f19` background, `#6366f1` primary accent) and headless server settings. |
| `.gitignore` | 13 | Excludes `.streamlit/secrets.toml`, `.env`, `venv/`, `__pycache__/`, `*.pyc`, and `*.db`. |
| `requirements.txt` | 7 | Python dependencies (`streamlit`, `groq`, `pypdf`, `pdf2image`, `pytesseract`, `pillow`, `scikit-learn`). |
| `packages.txt` | 2 | System-level APT dependencies for Linux/container environments (`tesseract-ocr`, `poppler-utils`). |
| `.devcontainer/devcontainer.json` | 33 | Python 3.11 Bookworm DevContainer / Codespaces configuration exposing port `8501`. |

*Note: Local workspace inspection also shows `candidates.db` (currently holding 3 jobs, 10 candidates, and 3 recruiter sessions) and `.streamlit/secrets.toml` for the `GROQ_API_KEY`.*

---

## 3. System Architecture

The application follows a clean three-tier modular architecture within a single-process Streamlit runtime:

```mermaid
flowchart TD
    UI["Presentation Layer (app.py)\nStreamlit UI, Responsive Dark CSS, Altair Charts"]
    AI["AI / NLP / OCR Layer (ai_helper.py)\nPyPDF, Tesseract OCR, TF-IDF + Cosine Sim, Groq Client"]
    DB["Persistence Layer (db.py)\nSQLite3 Connection, Migrations, CRUD, Aggregations"]
    SQLITE[("candidates.db\njobs | candidates | recruiter_sessions")]
    GROQ["Groq Cloud API\nModel: openai/gpt-oss-120b"]
    OCR["OS Binaries\nTesseract OCR & Poppler"]

    UI -->|"Auth, CRUD, Stats"| DB
    UI -->|"Extract, Parse, Score, JD Gen, Chat"| AI
    DB <--> SQLITE
    AI -->|"Chat Completions & JSON Mode"| GROQ
    AI -->|"Scanned PDF / Image Fallback"| OCR
```

### Technology Stack Details
- **Frontend & Layout:** Streamlit with injected CSS variables, CSS Grid/Flexbox responsive breakpoints (`1120px`, `1024px`, `960px`, `920px`, `860px`, `768px`, `640px`, `520px`), and `:has()` selectors for adapting KPI cards, forms, and Kanban columns across desktop and mobile viewports.
- **Data Visualization:** `altair` + `pandas` styled via `style_altair_dark()` for dark-mode integration.
- **LLM Engine:** `groq` Python SDK targeting `openai/gpt-oss-120b` for JD generation (`temperature=0.6`, `max_tokens=1500`), structured resume extraction (`response_format={"type": "json_object"}`, `temperature=0.2`), and conversational HR assistance (`temperature=0.5`, `max_tokens=1200`).
- **NLP Scoring:** `scikit-learn` (`TfidfVectorizer(stop_words='english', max_features=5000)` and `cosine_similarity`).
- **Document Processing:** `pypdf` for native digital PDFs, `pdf2image` + `pytesseract` + `Pillow` for scanned PDFs and image resumes (`.png`, `.jpg`, `.jpeg`).
- **Database:** Embedded `sqlite3` (`candidates.db`).

---

## 4. Module-by-Module Implementation

### 4.1 `app.py` — UI, Navigation & Workflows
- **Session & URL State Synchronization:** Reads `?auth=<token>` and `?tab=<tab_name>` from `st.query_params` at startup. Valid tokens restore recruiter identity from `recruiter_sessions` in SQLite across browser refreshes; signing out deletes the token from the database and clears query parameters.
- **Recruiter Login Portal (`render_login_page`):** Centered `480px` card layout supporting credential form submission and a `One-Click Instant Demo Login` (`Sarah Jenkins`, `Lead Technical Recruiter`).
- **Sidebar (`render_sidebar`):** Displays recruiter profile badge, 4-tab navigation radio (`Dashboard`, `Jobs & JD Management`, `Candidate Board`, `AI Recruiter Chat`), a 2×2 live pipeline summary (`Open Jobs`, `Candidates`, `Shortlisted`, `Avg Match`), `System Tools` (reload demo data if empty, or clear `candidates` table), and `Sign Out`.
- **View 1 — Recruitment Analytics Dashboard (`render_dashboard`):**
  - **4 KPI Cards:** Active Open Jobs, Candidates Screened (with interview count), Shortlisted Candidates (with conversion rate), and Average Candidate Match Score (with top candidate highlight).
  - **3 Altair Charts:** Candidate Pipeline Funnel across 6 stages, Match Score Distribution across 4 fit tiers (`80-100%`, `60-79%`, `40-59%`, `<40%`), and Top 10 In-Demand Skills frequency bar chart.
  - **Leaderboard:** Top 5 highest-scoring candidates with avatar rings, target role, skill tags, match pill, and stage badge.
- **View 2 — Jobs & JD Management (`render_jobs_page`):**
  - **Tab 1 (`Job Openings & Candidates Scoring`):** Inspect job metadata, full JD context, and per-candidate JD match progress bars, matched/missing skill chips, inline stage transitions, and persistent recruiter notes.
  - **Tab 2 (`AI Job Description Generator`):** Input title, department, location, experience level, and comma-separated skills; generate a 5-section Markdown JD via Groq; edit and publish to SQLite.
  - **Tab 3 (`Screen New Candidate for Job`):** Upload `.pdf`/`.png`/`.jpg`/`.jpeg` or paste raw text; extracts text, parses JSON profile via Groq, scores against the selected JD, inserts into `candidates`, and displays an immediate scorecard.
- **View 3 — Interactive Candidate Board (`render_candidate_board`):**
  - **Filter Bar:** Filter by target job, minimum match score slider (`0–100%`, step `5`), and text search (matching name, skills, summary, or email).
  - **Dual Display Modes:** Horizontal-scrolling 6-column Kanban board (`Applied`, `Screening`, `Shortlisted`, `Interview`, `Hired`, `Rejected`) with `290px` columns, or single-stage grid drill-down for compact screens. Each card supports inline stage changes and expandable contact/summary/notes details.
- **View 4 — Interactive AI Recruiter Chat (`render_chat_board`):**
  - Provides 4 one-click prompt suggestions (`Top 3 Candidates`, `Python Role Match`, `Draft Invite Email`, `Find Cloud Talent`) plus free-form chat input backed by the last 8 conversation turns and live database snapshots.

### 4.2 `ai_helper.py` — Extraction, Parsing & Scoring Pipelines

#### A. Cross-Platform OCR Detection (`configure_tesseract`)
Checks in order:
1. `st.secrets["TESSERACT_PATH"]` or `os.environ["TESSERACT_PATH"]`
2. System `PATH` via `shutil.which("tesseract")`
3. Standard Windows paths (`C:\Program Files\Tesseract-OCR\tesseract.exe`, `(x86)`, `%LOCALAPPDATA%`)
4. Common macOS/Linux paths (`/opt/homebrew/bin/tesseract`, `/usr/local/bin/tesseract`, `/usr/bin/tesseract`)

#### B. Multi-Format Text Extraction (`extract_text_from_file`)
- **PDFs:** Attempts native extraction first using `pypdf.PdfReader`. If extracted text is empty or shorter than 40 characters, falls back to converting pages with `pdf2image.convert_from_bytes` and running `pytesseract.image_to_string`.
- **Images (`.jpg`, `.jpeg`, `.png`):** Opens via `PIL.Image` and extracts text with `pytesseract.image_to_string`.
- **Error Handling:** Returns actionable, OS-specific installation instructions if Tesseract is unavailable.

#### C. Structured Resume Parsing (`parse_candidate_resume`)
Sends up to the first 4,500 characters of extracted resume text to Groq (`openai/gpt-oss-120b`) in JSON mode (`temperature=0.2`) to extract: `Name`, `Email`, `Phone`, `Skills` (array), `Summary` (2–3 sentences), and `Experience_Years`, with safe default fallbacks.

#### D. Hybrid JD Match Scoring (`compute_jd_match_score`)
Combines exact/substring skill matching with semantic TF-IDF similarity:
1. **Skill Overlap (`skill_match_pct`):** Checks each required job skill against `candidate_skills` (case-insensitive substring match) or word-boundary regex (`\b<skill>\b`) in `resume_text`. Defaults to `75.0%` if `required_skills` is empty.
2. **TF-IDF Cosine Similarity (`tfidf_score`):** Computes cosine similarity between `jd_text` and `resume_text` using `TfidfVectorizer(stop_words='english', max_features=5000)`, calibrated as `min(cos_sim * 160.0, 100.0)` (fallback `50.0` on error).
3. **Composite Formula:**
   - When required skills are defined: `0.60 * skill_match_pct + 0.40 * tfidf_score`
   - When no required skills are defined: `tfidf_score`
   - Clamped to `[0.0, 99.5]` and rounded to 1 decimal place.

### 4.3 `db.py` — Data Layer & Schema

#### Database Schema (`candidates.db`)
1. **`jobs`**: `id` (PK), `title`, `department`, `location`, `experience_level`, `required_skills` (JSON string), `description`, `status` (default `'Open'`), `created_at`.
2. **`candidates`**: `id` (PK), `job_id` (FK -> `jobs.id` `ON DELETE SET NULL`), `name`, `email`, `phone`, `skills` (JSON string), `summary`, `match_score` (REAL), `status` (default `'Applied'`), `notes`, `created_at`.
3. **`recruiter_sessions`**: `token` (PK, 32-char hex UUID), `recruiter_email`, `recruiter_name`, `recruiter_role`, `created_at`.

#### Notable Data Layer Behaviors
- **SQLite < 3.31.0 Safe Migration:** `init_db()` inspects `PRAGMA table_info` for `candidates` and `jobs` and adds missing `created_at` columns as `TEXT` without a non-constant default before backfilling with `datetime('now')`.
- **Automatic Initial Stage Assignment:** `insert_candidate()` assigns initial status automatically if none is provided: `Shortlisted` (`>= 75.0%`), `Screening` (`>= 50.0%`), or `Applied` (`< 50.0%`).
- **Demo Seeding (`seed_demo_data_if_empty`):** Seeds 3 sample roles (`Senior Python & AI Engineer`, `Frontend React & UI/UX Developer`, `DevOps & Cloud Infrastructure Lead`) and 8 sample candidates across all pipeline stages when tables are empty.

---

## 5. Recent Development History

Recent commits from `git log` show rapid iteration on stability, session UX, and responsive UI:
- `34b6d93`: Refactored `app.py` with a comprehensive CSS responsive grid engine and metric card layouts.
- `899f93a`: Standardized application branding to `ResumeScanner`.
- `4fe6a3d`: Added cross-platform Tesseract OCR auto-detection (Windows/macOS) and user-friendly fallback error messages.
- `f26801c`: Implemented persistent `recruiter_sessions` in SQLite and URL query parameter synchronization (`?auth=...&tab=...`).
- `05b3224`: Fixed SQLite version constraints during schema migration (`ALTER TABLE ... ADD COLUMN`).

---

## 6. Key Observations, Gaps & Recommendations

1. **Authentication Security (Demo vs. Production):**
   - *Observation:* In `app.py` (`render_login_page`), form login accepts any non-empty email and password without credential verification or password hashing, and stores the session token in the URL (`?auth=<token>`).
   - *Recommendation:* Before production deployment, replace with hashed user credentials (e.g., `bcrypt`/`argon2`) or SSO/OAuth, and use HTTP-only cookies or Streamlit's native auth (`st.login`) instead of exposing session tokens in query parameters.
2. **HTML Rendering & XSS Hygiene:**
   - *Observation:* `app.py` interpolates database fields (`cand['name']`, `cand['summary']`, `cand['email']`, `recruiter_name`, etc.) directly into `st.markdown(..., unsafe_allow_html=True)`.
   - *Recommendation:* Escape dynamic strings with `html.escape()` before injecting into HTML templates to prevent malformed markup or HTML/script injection from parsed resumes.
3. **Skill Matching Consistency Between Backend & UI:**
   - *Observation:* `ai_helper.compute_jd_match_score()` checks both `candidate_skills` and word boundaries in `resume_text`, whereas `render_jobs_page()` (`app.py`) recomputes `matched_skills` and `missing_skills` on display using only `cand["skills"]`.
   - *Recommendation:* Persist `matched_skills` and `missing_skills` (or skill match breakdown) in the `candidates` table at screening time so the UI always reflects the exact scoring breakdown.
4. **Cascading Delete Behavior:**
   - *Observation:* `candidates` declares `FOREIGN KEY (job_id) REFERENCES jobs (id) ON DELETE SET NULL`, while `db.delete_job()` explicitly executes `DELETE FROM candidates WHERE job_id = ?`.
   - *Recommendation:* Align the schema and `delete_job()` behavior depending on whether orphaned candidates should be preserved as general applications or deleted.
5. **LLM Context Scalability in Chat:**
   - *Observation:* `ask_hr_chat_assistant()` serializes all jobs and all candidates into the system prompt on every chat turn.
   - *Recommendation:* As candidate volume grows, introduce pre-filtering, pagination, or retrieval/tool-calling so prompts stay within model context limits.
6. **Automated Testing:**
   - *Observation:* The repository currently has no unit or integration test suite (e.g., `pytest` tests for `db.py` CRUD/migrations and `ai_helper.compute_jd_match_score`).
   - *Recommendation:* Add a `tests/` suite covering scoring edge cases, SQLite migrations, and mocked Groq/OCR responses.

---

## 7. Quick Start Reference

```bash
# 1. Install system OCR dependencies (macOS example)
brew install tesseract poppler

# 2. Set up Python environment & install packages
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# 3. Configure Groq API key in .streamlit/secrets.toml
# GROQ_API_KEY = "gsk_..."

# 4. Launch application
streamlit run app.py
```

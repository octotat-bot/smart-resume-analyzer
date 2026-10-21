# Smart Resume Analyzer with AI-Based Feedback: Project Report

| Field | Value |
| --- | --- |
| Project | Smart Resume Analyzer with AI-Based Feedback |
| Programme | Artificial Intelligence Capstone, SkillOrbit |
| Author | Mukund Mangla |
| Date | October 2026 |
| Repository | [github.com/octotat-bot/intern-skillorbit](https://github.com/octotat-bot/intern-skillorbit) |
| Live app | https://intern-skillorbit.vercel.app (API: https://resume-analyzer-api-7wa0.onrender.com) |

## Abstract

The Smart Resume Analyzer gives students an explainable, repeatable assessment of their resume for a chosen job role. A student uploads a PDF or DOCX file and picks one of five roles. The system returns a score out of 100, an ATS keyword-match score, the missing skills, a prioritized list of fixes and a downloadable PDF report.

The core is deterministic and rule-based, built with spaCy, NLTK and scikit-learn. The same resume and role always produce the same result, and every point carries the evidence that produced it. Text extraction handles two-column layouts, tables and scanned files, and flags them as ATS formatting risks. An optional retrieval-augmented layer uses Gemini to rewrite weak bullets from a 52-chunk knowledge base, cites its sources, and never changes a score.

On 12 labelled resumes, scores correlate with the expected quality bands at Pearson r = 0.955 and Spearman rho = 0.966; every resume lands within one band. The codebase has 336 automated tests with 98% backend line coverage. The stack is React with Tailwind CSS, Flask and SQLite, with deployment configured for Render and Vercel.

## 1. Introduction

Students rarely learn why a resume is rejected; this project shows them, with evidence, how a recruiter and an applicant tracking system (ATS) would read their resume for a specific role.

### 1.1 Background

Most companies receive applications through an ATS. The ATS extracts the text from each file, splits it into sections and indexes keywords so recruiters can search and filter. A resume can therefore be filtered out for reasons unrelated to the candidate's ability: a two-column template that scrambles the text, a scanned file with no text at all, or skills written in words the recruiter does not search for.

### 1.2 Problem statement

Students write resumes without knowing ATS requirements, which technical skills a role expects, formatting conventions, keyword optimisation or role-specific expectations. Existing online checkers often return a single opaque number that can change between runs, with no explanation of what to fix first.

### 1.3 Objectives

The application lets a user:

1. Upload a resume in PDF or DOCX format.
2. Extract and process its content, detecting sections and contact details.
3. Receive a resume score out of 100.
4. Check ATS compatibility, including layout risks.
5. Compare their skills against a chosen role.
6. Receive prioritized improvement suggestions.
7. View the results on a dashboard and download them as a PDF report.

### 1.4 Scope and constraints

- **Deterministic scoring.** Scoring, ATS matching and feedback are rule-based. No language model is involved in any score.
- **Explainability.** Every score check and suggestion returns the evidence that triggered it.
- **Optional AI layer.** Generative feedback is an add-on. The app works fully without an API key.
- **Out of scope**, following the brief: deep learning models, language model training, complex recommendation engines, enterprise authentication and large-scale cloud architecture. There is no login.
- **Five roles**: Data Analyst, Web Developer, AI/ML Engineer, Cloud Engineer and Full Stack Developer.

## 2. Literature and tool survey

The design combines classic, explainable NLP for anything that is scored with retrieval-augmented generation only for optional advice, because scores must be reproducible while advice can be open-ended.

### 2.1 How applicant tracking systems read resumes

An ATS converts the uploaded file to plain text, recognises standard section headings, extracts contact details and indexes keywords. Recruiters then search or rank candidates by those keywords. Three practical consequences follow. Layouts that break text order (columns, tables, text boxes) or contain no text (scans) are read badly. Non-standard headings may not be recognised. Skills phrased differently from the job posting may not match a search.

### 2.2 Limits of existing resume checkers

Public checkers typically give one overall score with little explanation of how it was computed. Tools that rely on a language model for scoring can return different numbers for the same file. Neither helps a student decide what to fix first. This project instead makes every point traceable and every run identical.

### 2.3 NLP techniques used

| Technique | Library | Used for |
| --- | --- | --- |
| Rule-based extraction and regular expressions | Python `re` | Contact details, dates, degrees, metrics |
| Phrase matching | spaCy `PhraseMatcher` | Finding skills and their aliases in text |
| Lemmatisation | spaCy `en_core_web_sm` | Matching plural and inflected skill names |
| Named-entity recognition | spaCy | Candidate name, institution fallback |
| Stemming | NLTK `PorterStemmer` | Normalising words for TF-IDF |
| TF-IDF and cosine similarity | scikit-learn | Wording similarity between resume and role |
| Layout analysis | pdfplumber word coordinates | Detecting two-column pages |

### 2.4 Retrieval-augmented generation

Retrieval-augmented generation (RAG) gives a language model a small set of retrieved passages and asks it to answer only from them. This reduces unsupported claims and lets each statement cite its source. Here, RAG is used only for optional bullet rewrites and skill-gap explanations, and the output is validated before display (section 4.8).

## 3. Requirements and system design

The system is a React single-page app talking to a Flask API; a deterministic engine produces every score, and an optional AI layer sits beside it so a failure there can never break an analysis.

### 3.1 Requirements

| Type | Requirement |
| --- | --- |
| Functional | Upload PDF/DOCX up to 5 MB; reject other types, empty, corrupted, password-protected and over-10-page files with clear errors |
| Functional | Detect sections and contact details; store the parsed resume |
| Functional | Score out of 100 across six parameters, with evidence per check |
| Functional | ATS match against a chosen role: covered and missing skills, layout risk |
| Functional | Prioritized suggestions; dashboard; downloadable PDF report |
| Functional | Optional AI mode with cited rewrites, falling back to rules on any failure |
| Non-functional | Determinism: same file and role give the same output |
| Non-functional | Explainability: every number traceable to evidence |
| Non-functional | Privacy: the uploaded file is never written to disk |
| Non-functional | Accessibility and responsiveness: keyboard use, screen readers, phone widths, dark and light themes |

### 3.2 Architecture

![System architecture: the browser calls the Flask API, which feeds three layers: parse and store, the deterministic engine, and the optional AI layer](figures/architecture.svg)

Solid arrows always run. The dashed path runs only in AI mode, and any failure there falls back to the rule-based result.

### 3.3 Request flow

1. The browser posts the file to `POST /api/resumes`. The API checks type, size and file signature, parses the file in memory and stores the extracted text, sections, contact details and parse quality. It returns a resume id.
2. The dashboard calls `GET /api/resumes/{id}/analysis?role=...&mode=rules|ai`. The API loads the parsed resume and runs the scorer, ATS matcher and rule engine.
3. In AI mode only, the RAG layer retrieves guidance and calls the language model. Any error returns `ai_available: false` with a reason.
4. `GET /api/resumes/{id}/report` renders the same analysis as a PDF.

### 3.4 Data model

One SQLite table, `resumes`, stores the filename, file type, raw and cleaned text, and four JSON columns: sections, contact details, parse quality and text statistics. Analyses are not stored. They are recomputed on request in about 100 ms, so they always reflect the current rules.

Roles live in `roles.json`. Each role has weighted must-have requirements (each satisfied by any of several equivalent skills), unweighted nice-to-have skills and aliases. The catalogue covers 174 skills and 106 aliases and is validated at startup.

### 3.5 API

| Method | Endpoint | Returns |
| --- | --- | --- |
| POST | `/api/resumes` | Resume id, parse quality, detected sections |
| GET | `/api/resumes/{id}` | Parsed text, sections, contact details |
| GET | `/api/roles` | Roles with their requirements |
| GET | `/api/resumes/{id}/analysis` | Score, ATS match, suggestions, optional AI feedback |
| GET | `/api/resumes/{id}/report` | The analysis as a PDF file |
| GET | `/api/health` | Liveness check |

Every error has the same JSON shape, `{"error": code, "message": text}`, with a matching HTTP status: 400, 404, 413, 415, 422 or 500.

### 3.6 Key design decisions

| Decision | Reason |
| --- | --- |
| Rule-based core; LLM only in an optional layer | Scores must be reproducible and explainable; the app must work with no API key |
| Validate LLM output against its citations | Prevents ungrounded advice and invented metrics |
| Layout risk lowers the ATS score, not the resume score | Separates content quality from machine readability |
| All tunables in one config file | Weights can be calibrated in one place; the code asserts each parameter's checks sum to its weight |
| SQLite without an ORM | One table, no migrations, fewer dependencies |
| Files parsed in memory only | Privacy; only the extracted text is needed |

## 4. AI logic implementation

The analysis is a pipeline of explainable steps: extract text, measure how readable the file is, find sections, score 27 checks, match role skills, then fire 40 feedback rules. Each step records its evidence.

### 4.1 Text extraction

- **PDF.** pdfplumber reads each word with its coordinates. If pdfplumber fails or finds no text, PyMuPDF takes over.
- **Two-column detection.** A page is two-column when at least 30% of its lines contain a horizontal gap of 40 points or more, and the text after those gaps starts at the same x position (within 12 points) on at least 60% of them. Such pages are re-read column by column: the full-width header first, then the left column, then the right. Right-aligned dates in a single-column resume create wide gaps on only a few lines, so they do not trigger this.
- **DOCX.** python-docx reads paragraphs and table cells in document order, plus page headers (where templates often place contact details) and hyperlink targets.
- **Rejected files.** Corrupted, password-protected, empty and over-10-page files return a clear 422 error.

### 4.2 Parse quality and ATS formatting risk

Parse quality starts at 100 and each detected issue subtracts a penalty. The result is good (85 or more), fair (60 or more) or poor. Anything below good is shown as an ATS formatting risk.

| Issue | Penalty | Detected when |
| --- | --- | --- |
| Non-extractable text | 80 | Fewer than 100 characters extracted (a scan if images are present) |
| Too short | 30 | Fewer than 75 words |
| Multi-column layout | 25 | The gap rule in 4.1 fires on a page |
| Few sections | 20 | Fewer than 3 scored sections recognised |
| Fragmented text | 20 | Over 50% very short lines, or over 30% of lines start mid-sentence |
| Tables | 20 | One or more tables found |
| Too long | 10 | Over 3 pages or 2,000 words |
| Images | 5 | Images present in a readable file |

### 4.3 Section detection and contact extraction

Text is first normalised: ligatures fixed, invisible and private-use characters removed, quotes straightened and bullets stripped (their count and style are kept for later checks). A line is a heading if it matches one of three rules:

1. An inline heading such as `Skills: Python, SQL`, only when the label contains a section keyword, so sub-labels like `Languages: Python` stay inside the skills section.
2. An exact alias in any case, from over 70 aliases such as "Work Experience" or "Academic Projects".
3. An ALL-CAPS or colon-terminated short line containing a section stem, such as "TECHNICAL SKILLS & PROFICIENCIES". Title Case is excluded, so a project called "Skill Matcher App" is not mistaken for a heading.

Text before the first heading is the contact block. Email, phone, LinkedIn and GitHub are found with regular expressions; phone candidates made only of years are rejected. The name comes from spaCy PERSON entities on the top lines, with a capitalised-words fallback.

### 4.4 Resume score

| Parameter | Points | Checks |
| --- | --- | --- |
| Contact | 10 | Email 3, phone 3, LinkedIn 2, GitHub 2 |
| Structure | 20 | Education, skills, projects, experience present (4 each); section order 4 |
| Skills | 20 | Section present 5; at least 2 labelled categories 5; 5 to 30 skills listed 10 |
| Projects | 20 | Count against an ideal of 3 (6); technology named per project 5; bullets opening with a strong verb 5; quantified results 4 |
| Education | 10 | Degree 4, institution 3, year 3 |
| Quality | 20 | Length 5; strong vs weak verbs 5; no first person 4; no filler 3; one bullet style 2; one date format 1 |

Projects are split into entries: a title line such as "Churn Model | Python" starts an entry, and description lines attach to it. Verb strength uses base-form verb lists with generated inflections. Verbs that are also nouns (engineer, design, lead) count only in past or -ing form, so "Engineer at Google" is not an action verb. A metric is a number that is neither a bare year nor glued to letters, so "EC2" is not a metric. Checks that reward the absence of a problem scale with length up to 150 words, because a near-empty resume has nothing to get wrong (section 7.4).

### 4.5 Skill detection

Three deterministic strategies are combined:

1. A spaCy `PhraseMatcher` over lower-cased text, for skill names and aliases such as `js` to JavaScript and `ml` to machine learning.
2. A second `PhraseMatcher` over noun lemmas, so "dashboards" and "REST APIs" match while verbs keep their form ("excelled" never becomes Excel).
3. Exact-case boundary patterns for ambiguous short names (R, C, Go, Excel), which reject "R&D", "C#", "C++" and "Go-to".

Mentions under hobbies, or after intention phrases such as "want to learn", are ignored and reported as such.

### 4.6 ATS score

Each must-have requirement has a weight and is satisfied by any of its alternatives, so SQL accepts PostgreSQL or BigQuery. The score blends weighted keyword coverage with TF-IDF similarity to a role description, then subtracts a formatting penalty:

```
keyword   = 100 × (0.7 × must-have coverage + 0.3 × nice-to-have coverage)
wording   = 100 × min(1, cosine(resume, role description) / 0.35)
ATS score = clamp(0.8 × keyword + 0.2 × wording − 15 × (100 − parse quality) / 100, 0, 100)
```

The TF-IDF model uses unigrams and bigrams, with words reduced by NLTK's Porter stemmer. The ATS score is a transparent heuristic, not a vendor-verified metric: real systems are configured differently by each employer.

### 4.7 Feedback rule engine

Each rule is a small function that inspects the parsed resume, score and ATS result. It returns findings with a priority, an estimated impact and the evidence that triggered it. Impact is measured in score points (the exact points lost on related checks), in ATS points (what the gap is worth under the formula above), or as readability only. Suggestions are sorted by priority, then impact. When no text could be extracted, only the formatting rule runs, so the one fix that matters is not buried.

| Category | Rules | Examples |
| --- | --- | --- |
| Contact | 5 | Add a phone number; add your GitHub profile |
| Structure | 8 | Add an internships section; add certifications |
| Skills | 6 | Missing must-have skill: SQL; group skills into categories |
| Projects | 6 | Quantify project results; name the tech stack |
| Experience | 2 | Quantify your experience; replace weak verbs |
| Education | 2 | Complete education details; add your CGPA |
| Writing quality | 8 | Remove first-person pronouns; use one date format |
| ATS | 3 | Fix formatting risk; mirror the role's wording |

The full catalogue of 40 rules is in Appendix A.

### 4.8 Optional AI layer

1. **Knowledge base.** 52 self-authored chunks: 19 resume guidelines, 8 ATS guidelines and 25 role snippets (5 per role). Each chunk declares the roles and resume areas it applies to.
2. **Retrieval.** Chunks are embedded with TF-IDF and stored in an 11 KB NumPy file shipped with the code. The query combines the role, missing skills and weak areas. Chunks for other roles are excluded, chunks covering weak areas are boosted, and the top 6 always include at least 2 role-specific chunks.
3. **Generation.** Gemini rewrites up to 4 weak bullets and explains up to 4 missing skills, using only the retrieved chunks and citing their ids. The provider sits behind an interface, so it can be swapped.
4. **Validation.** An item is kept only if every cited id was retrieved, its original bullet was one that was sent, and a rewrite adds no number missing from the original. Unknown metrics must be placeholders such as [X%].
5. **Fallback.** A missing key, timeout or invalid response returns the rule-based analysis with `ai_available: false` and the reason. The retrieved guidance is still shown.

## 5. Implementation

The backend is about 4,100 lines of Python in small single-purpose modules, with 2,100 lines of tests; the frontend is a React app with 13 components and three pages.

### 5.1 Technology stack

| Layer | Technology (version used) |
| --- | --- |
| Frontend | React 18, Vite 5, Tailwind CSS 4, Recharts 3.10, Axios, React Router, react-dropzone |
| Backend | Python 3.11, Flask 3.1, flask-cors, gunicorn |
| Parsing | pdfplumber 0.11, PyMuPDF 1.28, python-docx 1.2 |
| NLP | spaCy 3.8 with `en_core_web_sm`, NLTK 3.10, scikit-learn 1.9 |
| Database | SQLite through Python's `sqlite3` |
| Optional AI | google-genai 1.75 (Gemini), NumPy vector store |

### 5.2 Backend modules

| Module | Responsibility |
| --- | --- |
| `config.py` | Every weight, threshold, limit and word list |
| `extract.py` | PDF and DOCX text extraction, two-column detection |
| `parser.py` | Normalisation, sections, contact details, parse quality |
| `skills.py`, `roles.py` | Skill matcher; role catalogue loading and validation |
| `resume_features.py` | Verbs, entries, metrics, pronouns, filler, dates |
| `scorer.py` | The /100 rubric |
| `ats.py` | ATS keyword match and TF-IDF similarity |
| `feedback.py` | The 40-rule engine |
| `analysis.py` | Orchestration and AI fallback |
| `kb.py`, `rag.py`, `llm.py` | Knowledge base, retrieval and validation, LLM provider |
| `report.py` | PDF report generation |
| `routes/`, `errors.py`, `db.py` | HTTP endpoints, JSON errors, persistence |

### 5.3 Frontend and user experience

- **Upload page.** Role selection cards, a drag-and-drop zone with client-side type and size checks, upload progress and inline errors.
- **Dashboard.** One overview panel holds the resume score ring, the ATS match with coverage meters, and a Recharts bar chart of the six parameters. Tabs below hold the improvements list, the skills match and the full score breakdown table.
- **Controls.** The target role and the Rules / AI-Enhanced mode can be switched in place. The role, mode and tab live in the URL, so every view can be linked.
- **Design.** A minimal, near-monochrome design that defaults to dark mode, with a light theme. Colour is used only for meaning: status, priority and the chart. Charts use a colour-blind-validated palette.
- **Accessibility.** Keyboard-navigable tabs and controls, labelled meters and charts, status shown by text as well as colour, reduced-motion support, and layouts checked at 375 px phone width.
- **States.** Loading skeletons, error panels with retry, and an empty state when nothing needs fixing.

### 5.4 Report generation

The Report button downloads a PDF of the current analysis. It contains a summary, formatting risks, prioritized suggestions with evidence, the skills match, the full score breakdown and, in AI mode, the AI insights. The backend builds it as HTML (all resume text escaped) and lays it out on A4 pages with PyMuPDF, then stamps page numbers. No extra dependency is needed.

### 5.5 Configuration and secrets

All tunables are in `config.py`, which asserts that each parameter's checks add up to its weight. Environment-specific values (allowed origins, database path, upload limit, optional Gemini key) come from `.env` files, documented in `.env.example`. No secret is stored in code. Two scripts start and stop both services locally, picking a free port if the default is busy.

## 6. Testing

The backend has 336 automated tests with 98% line coverage; every scoring parameter, every one of the 40 feedback rules and every API error path is tested.

### 6.1 Strategy

- **Unit tests** for normalisation, heading detection, contact and name extraction, two-column detection, verb and metric detection, skill matching, each scoring parameter and the ATS formula.
- **Rule tests** that build a resume with exactly one problem and check that the matching rule fires, plus a strong resume that triggers almost nothing.
- **API tests** for every endpoint and error code, including the PDF report.
- **AI layer tests** with a fake language model, plus a stubbed Gemini client to check the SDK is called correctly. Citation validation, number checks, caching and every fallback path are covered.
- **Consistency tests** that fail if the shipped vector index is stale or the documentation is missing a rule.
- **Frontend checks**: linting and a production build on every change, plus screenshots of each page in both themes and at phone width.

### 6.2 Fixture resumes

Test resumes are generated in code, so tests are reproducible and the repository holds no binary fixtures:

| Fixture | Purpose |
| --- | --- |
| Good resume (PDF and DOCX) | All sections, full contact details; must score 100 and give identical sections in both formats |
| Weak resume | Sparse, first-person, filler; must land in "Needs work" |
| Two-column PDF | Must be detected, read column by column and flagged as a risk |
| Scanned PDF | Image only; must be flagged non-extractable and score 0 |
| Table DOCX, header contact DOCX | Content in table cells and page headers must be found |
| Corrupted, password-protected, over-long files | Must be rejected with a clear error |

### 6.3 Edge cases handled

Empty files, wrong extensions, files whose content does not match their extension, files over 5 MB, scanned PDFs, corrupted DOCX and PDF files, encrypted PDFs, resumes with missing sections, and resumes with no detectable text all return a defined, tested result.

### 6.4 Bugs found by tests and reviews

| Bug | Fix |
| --- | --- |
| US phone numbers lost their opening bracket | Allow a leading bracket in the phone pattern |
| Runs of years such as "2019 - 2023 2020" read as a phone number | Reject candidates made only of years |
| "2023," counted as a metric | Match proper thousands separators only |
| Score parameters displayed in alphabetical order | Turn off JSON key sorting in Flask |
| Dashboard overflowed on phones | Explicit single-column grids with shrinkable children |
| Near-empty resumes earned points for "no mistakes" | Scale absence checks by content (section 7.4) |

## 7. Evaluation and results

On 12 labelled resumes the scores rank resumes almost exactly as a reviewer would (Spearman rho 0.966); 8 of 12 land in their expected band and all 12 within one band.

### 7.1 Dataset and method

Twelve synthetic student resumes were written to cover the quality range, all five roles and four layouts: single-column PDF and DOCX, two-column PDF, table DOCX and a scanned image PDF. Each was assigned an expected band **before** it was scored:

| Band | Range | Meaning |
| --- | --- | --- |
| Excellent | 85-100 | Complete, well structured, quantified, role-relevant |
| Good | 70-84 | Solid with a few clear gaps |
| Fair | 50-69 | Usable but with several significant problems |
| Needs work | 0-49 | Incomplete, vague or unreadable |

Each resume is rendered to a real file and run through the full pipeline, exactly as an upload would be. The script `backend/evaluation/run_evaluation.py` regenerates the results.

### 7.2 Results

![Each resume's score against its expected band: 8 of 12 inside the band, the 4 misses all score high](figures/evaluation-scores.svg)

The ranking holds across the whole range: excellent resumes score 98 and 100, unreadable or near-empty ones 0 to 37.

| Metric | Before calibration | After calibration |
| --- | --- | --- |
| Pearson r (score vs band midpoint) | 0.940 | 0.955 |
| Spearman rho (score rank vs band order) | 0.966 | 0.966 |
| Mean absolute error vs band midpoint | 12.2 points | 9.8 points |
| Mean distance outside the band | 3.2 points | 1.3 points |
| Band accuracy | 58% | 67% |
| Within one band | 100% | 100% |

### 7.3 Where scores and labels disagree

All four misses score one band too high, by 2 to 6 points past the band edge. Two are tidy but short resumes (a web developer with few metrics at 90, a cloud intern with an uncategorised skill list at 88). The other two are a fresher with no experience section (71) and a resume locked in a table layout (73). The table resume's layout problem lowers its ATS score, not its resume score, by design.

### 7.4 Calibration

The first run showed every miss over-scored. The cause was a logic flaw rather than a weight choice: checks that reward the absence of a problem (no pronouns, no filler, consistent bullets and dates) gave full credit to near-empty resumes, which have nothing to get wrong. Those checks now scale with content up to 150 words. Weights were deliberately not tuned to hit these 12 labels, because with a small, self-labelled set that would overfit.

### 7.5 Threats to validity

- The set is small (12 resumes) and synthetic.
- The bands were assigned by the author who wrote the rules, so this is not an independent validation.
- The ATS score is a heuristic and is not compared against any commercial ATS.

Labelling 30 or more real, anonymised resumes by two independent reviewers is the most valuable next step.

## 8. Deployment

The API runs on Render and the frontend on Vercel, both on free tiers.

### 8.1 Backend on Render

A Render Blueprint (`render.yaml`) creates the web service from the `backend` folder. The build installs the requirements and downloads the spaCy model. Gunicorn serves `create_app()` with 2 workers of 4 threads, preloading the app so spaCy loads once. The health check is `/api/health`. The free plan's disk is temporary, so stored resumes disappear on restart. This is acceptable for a demo because analyses are recomputed on request.

### 8.2 Frontend on Vercel

Vercel builds the `frontend` folder with Vite. `vercel.json` rewrites every path to `index.html`, so links such as `/analysis/12` work when opened directly.

### 8.3 Configuration

| Variable | Where | Purpose |
| --- | --- | --- |
| `CORS_ORIGINS` | Render | The Vercel URL allowed to call the API |
| `VITE_API_BASE_URL` | Vercel | The Render URL the frontend calls |
| `GEMINI_API_KEY` | Render | Optional; enables AI mode |
| `DATABASE_PATH`, `MAX_FILE_SIZE_MB` | Render | Storage location and upload limit |

CORS allows only the configured frontend and exposes the report filename header. Secrets are set in each platform's dashboard, never committed.

### 8.4 Verification and local running

Running gunicorn locally with the deploy command served health checks, uploads and analyses. Requests from the configured origin received CORS headers; other origins received none. For development, `./scripts/start.sh` starts both services (or `--prod` for gunicorn and a built frontend) and `./scripts/stop.sh` stops them.

The deployed system was verified the same way: the health check, an upload, the analysis (the fresher sample scored 71, as it does locally), the PDF report and CORS from the Vercel origin all worked.

Live URLs:

- App: https://intern-skillorbit.vercel.app
- API: https://resume-analyzer-api-7wa0.onrender.com (health check at `/api/health`)

The free Render plan sleeps after 15 minutes without traffic, so the first request after a pause takes up to a minute.

## 9. Conclusion and future work

The project delivers every module in the brief: upload and parsing, a resume score out of 100, an ATS keyword checker for five roles, smart feedback, and a dashboard with a downloadable report. Every result is reproducible and backed by evidence.

### 9.1 Contributions

- An explainable scoring rubric of 27 checks, each returning its points and the evidence behind them.
- Layout-aware extraction that detects two-column pages, tables and scans, and reports them as ATS risks instead of silently mis-scoring.
- A skill matcher that handles aliases, plurals and ambiguous short names such as R, C and Go.
- A 40-rule feedback engine whose suggestions carry priority, estimated impact and evidence.
- An optional AI layer whose output must cite retrieved sources and cannot invent numbers, and which never affects the score.
- An evaluation that found and fixed a real scoring flaw, reported with its before and after numbers.

### 9.2 Limitations

- The evaluation set is small, synthetic and labelled by the author.
- English only. Scanned resumes are detected but not read with OCR.
- Roles and skills come from a hand-written catalogue of five roles.
- The ATS score is a heuristic, not a measurement of any real ATS.
- On Render's free plan, stored resumes do not survive a restart.

### 9.3 Future work

1. Independent labelling of 30 or more real, anonymised resumes to validate and calibrate the weights.
2. Job-description upload, building a custom role from any posting.
3. OCR for scanned resumes.
4. More roles and languages.
5. Persistent storage, so students can track their score across versions.

## References

- [spaCy documentation](https://spacy.io/) (PhraseMatcher, lemmatizer, named entities)
- [NLTK documentation](https://www.nltk.org/) (Porter stemmer)
- [scikit-learn documentation](https://scikit-learn.org/) (TF-IDF vectorizer, cosine similarity)
- [pdfplumber](https://github.com/jsvine/pdfplumber), [PyMuPDF](https://pymupdf.readthedocs.io/), [python-docx](https://python-docx.readthedocs.io/)
- [Flask documentation](https://flask.palletsprojects.com/), [React](https://react.dev/), [Tailwind CSS](https://tailwindcss.com/), [Recharts](https://recharts.org/)
- [Gemini API documentation](https://ai.google.dev/gemini-api/docs)
- Project repository: [github.com/octotat-bot/intern-skillorbit](https://github.com/octotat-bot/intern-skillorbit), including `docs/ai_logic.md`, `docs/api.md` and `docs/evaluation.md`

## Appendix A. Feedback rule catalogue

| ID | Rule | Category | Priority |
| --- | --- | --- | --- |
| C01 | Add an email address | Contact | High |
| C02 | Add a phone number | Contact | High |
| C03 | Add your LinkedIn profile | Contact | Medium |
| C04 | Add your GitHub profile | Contact | Medium |
| C05 | Put your name on the first line | Contact | Medium |
| S01 | Add an Experience / Internships section | Structure | High |
| S02 | Add a Projects section | Structure | High |
| S03 | Add a Skills section | Structure | High |
| S04 | Add an Education section | Structure | High |
| S05 | Add a short professional summary | Structure | Low |
| S06 | Reorder your sections | Structure | Medium |
| S07 | Add certifications | Structure | Low |
| S08 | Add achievements | Structure | Low |
| K01 | Group your skills into categories | Skills | Medium |
| K02 | List more skills | Skills | High |
| K03 | Trim your skills list | Skills | Medium |
| K04 | Missing must-have skill | Skills | High |
| K05 | Consider adding nice-to-have skills | Skills | Low |
| K06 | Show your listed skills in action | Skills | Medium |
| P01 | Add more projects | Projects | High |
| P02 | Quantify your project results | Projects | High |
| P03 | Name the tech stack in each project | Projects | Medium |
| P04 | Start project bullets with action verbs | Projects | Medium |
| P05 | Describe each project | Projects | Medium |
| P06 | Focus on your best projects | Projects | Low |
| X01 | Quantify your experience | Experience | Medium |
| X02 | Replace weak verbs in your experience | Experience | Medium |
| E01 | Complete your education details | Education | Medium |
| E02 | Add your CGPA | Education | Low |
| Q01 | Add more content | Quality | High |
| Q02 | Shorten the resume | Quality | Medium |
| Q03 | Remove first-person pronouns | Quality | Medium |
| Q04 | Cut filler phrases | Quality | Medium |
| Q05 | Use one bullet style | Quality | Low |
| Q06 | Use one date format | Quality | Low |
| Q07 | Shorten long bullets | Quality | Low |
| Q08 | Vary your action verbs | Quality | Low |
| A01 | Fix ATS formatting risk | ATS | High |
| A02 | Mirror the role's wording | ATS | Medium |
| A03 | State skills you actually have | ATS | Low |

## Appendix B. Role requirements

| Role | Must-have requirements (each accepts equivalent skills) |
| --- | --- |
| Data Analyst | SQL; Python or R; Excel; Tableau / Power BI; Statistics; Data visualization; Data cleaning |
| Web Developer | HTML; CSS; JavaScript; React / Angular / Vue; Responsive design; Git; REST APIs |
| AI/ML Engineer | Python; Machine learning; Deep learning; ML framework (TensorFlow / PyTorch / scikit-learn); NumPy / pandas; Statistics; Model evaluation and feature engineering |
| Cloud Engineer | AWS / Azure / GCP; Linux; Docker; Kubernetes; CI/CD; Terraform / IaC; Networking; Scripting (Python / Bash) |
| Full Stack Developer | JavaScript; React / Angular / Vue; Backend framework; SQL / NoSQL database; REST APIs; HTML; CSS; Git |

## Appendix C. Knowledge base

The 52 chunks are all self-authored. Role snippets are synthesized from requirements common in entry-level postings, not copied from any posting.

| Group | Chunks | Covers |
| --- | --- | --- |
| Resume guidelines | 19 | Contact, summary, section order, bullet formula, action verbs, metrics, projects, skills, education, certifications, length, tone, consistency, internships, tailoring |
| ATS guidelines | 8 | How an ATS reads a file, columns, tables and graphics, file types and scans, headings, keywords, fonts, what an ATS score means |
| Role snippets | 25 | Five per role: responsibilities, required skills, why key skills matter, project ideas, example bullets |

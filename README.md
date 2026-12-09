## Hi, I'm Madihah 👋

I build LLM agents, RAG and data pipelines, and I test whether they work.

I started in finance: audit at Deloitte, then regulatory reporting to Bank Negara Malaysia at SMBC. That's where I learned that a number is only useful if it can be trusted. I bring the same habit to AI: every project here has an evaluation, a cost per run and the rules kept in code where they can be tested.

### Projects

| Project | What it does | Result |
|---|---|---|
| [**Quran-RAG**](https://github.com/MdhhMnsr/Quran-RAG) | Ask a question about the Quran in English, Malay or Arabic. Vector search plus a reranker, answers grounded only in the retrieved verses, with a citation check. Rebuilt in LangChain, LangGraph and LangSmith. | Right verse in the top 5 for **45 of 50** test questions |
| [**Whatsapp-Automation**](https://github.com/MdhhMnsr/Whatsapp-Automation) | Builds the daily attendance list for a 95-member online Quran circle (about 65 active) from WhatsApp messages. Claude reads the messages; plain code applies the rules. Deployed with Docker on Google Cloud Run. | **28 of 29** agreement with a manual reading, about 4 US cents a run, in daily use since Nov 2026 |
| [**Quran-Translation-Checker**](https://github.com/MdhhMnsr/Quran-Translation-Checker) | An AI agent that checks each Malay verse against its English meaning, with guardrails: step limit, read-only tools, cost per run and human review of every flag. | **9 of 10** planted errors caught, 0 false alarms |

**In progress:** an auditable accounts-payable agent: a Python MCP server over a mock ERP, with three-way-match rules in code and human approval before any posting.

### Live apps

The code for these is private. Design improvements and feature additions are rolled out as the app matures.

- [**Connect The Meaning**](https://connectthemeaning.netlify.app): read each ayah of a surah and pick its meaning. All 114 surahs, with English, Malay and Urdu meanings, sign-in and saved progress.
- [**Ayah Match**](https://ayahmatch.com): a Quran memorisation game with Google and email sign-in, cross-device progress and game analytics in PostgreSQL.

### Tools I use

Python · SQL (PostgreSQL, MySQL) · Claude API · LangChain · LangGraph · LangSmith · Voyage AI · Chroma · Supabase · Databricks · Tableau · JavaScript

### Contact

[LinkedIn](https://www.linkedin.com/in/madihah-mansor/)

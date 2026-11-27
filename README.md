# Hi, I'm Azeem 👋

**Computer Science graduate building data engineering skills on top of an AI/ML background**
Python · SQL · PostgreSQL · ETL pipelines · RAG and LLM applications

I like the unglamorous part of data work that decides whether results can be trusted: getting data in reliably, checking it, and shaping it into tables people can query with confidence. I come from AI/ML (NLP, generative AI, RAG), so I also care about the data that sits behind AI systems.

## 🔧 Featured project: Weather Data Pipeline

An end-to-end pipeline that collects hourly weather for five Pakistani cities from the Open-Meteo API, validates it, converts it to Parquet and loads it into a PostgreSQL star schema.

**What it demonstrates**
- **Layered storage (bronze / silver / gold):** raw API responses are kept untouched, so everything downstream can be rebuilt after a bug fix.
- **Reliable extraction:** retries with exponential backoff, timeouts, and a one-year backfill that downloads month by month and resumes where it stopped.
- **Data quality gates:** schema, null and range checks. Bad files are quarantined with an error report and never reach the warehouse.
- **Clean transformation:** typed columns, UTC timestamps, deduplication where runs overlap.
- **Warehouse modelling:** a star schema (fact and dimension tables) in PostgreSQL, with idempotent upserts so a load can be re-run safely.
- **Reproducible setup:** the database runs in Docker, and configuration lives in environment variables.

**Stack:** Python · pandas · Parquet · PostgreSQL · Docker · Git

👉 **[View the repository](https://github.com/<your-username>/weather-pipeline)** (architecture diagram and setup instructions in the README)

## 🧰 Tech I use
<h3>🛠️ Technologies & Tools</h3>
<p align="left">
  <img src="https://skillicons.dev/icons?i=python" alt="Python" height="45"/>
  <img src="https://skillicons.dev/icons?i=postgres" alt="PostgreSQL" height="45"/>
  <img src="https://skillicons.dev/icons?i=docker" alt="Docker" height="45"/>
  <img src="https://skillicons.dev/icons?i=git" alt="Git" height="45"/>
  <img src="https://skillicons.dev/icons?i=github" alt="GitHub" height="45"/>
  <img src="https://skillicons.dev/icons?i=vscode" alt="VS Code" height="45"/>
  <img src="https://skillicons.dev/icons?i=fastapi" alt="FastAPI" height="45"/>
  <img src="https://skillicons.dev/icons?i=django" alt="Django" height="45"/>
</p>
| Languages | Python, SQL |
| Data | PostgreSQL, pandas, Parquet, JSON APIs |
| Pipelines | Custom ETL in Python, validation and quarantine, idempotent loads |
| Backend and APIs | FastAPI, Django, REST APIs |
| AI / ML | scikit-learn, NLP, LangChain, RAG pipelines |
| Tooling | Docker, Git and GitHub |

## 📚 Currently learning (next on my roadmap)

- **Apache Airflow:** scheduling and monitoring the weather pipeline
- **Testing:** pytest for the pipeline's validation and loading logic
- **dbt and data warehousing:** tested, documented transformations
- **PySpark and cloud storage:** working with larger datasets

I update this list as each item becomes a working project.

## 🧭 How I like to build data pipelines

1. **Keep the raw data.** Never overwrite what the source gave you.
2. **Validate at the boundary.** Reject or quarantine bad data before it spreads.
3. **Make every step safe to re-run.** Idempotent loads, resumable downloads, atomic writes.
4. **Fail loudly.** Clear errors and exit codes beat silent wrong numbers.
5. **Document the decisions,** not just the commands.

## 📫 Let's connect

- LinkedIn: https://www.linkedin.com/in/azeemaslam123/
- Email: azeemaslamansari321@gmail.com

Open to **Junior Data Engineer** and **Associate AI/ML** roles. Happy to talk about data pipelines, RAG, or the data behind AI products.



---

## 📊 GitHub Statistics

<p align="center">
  <img
    src="https://github-readme-stats.vercel.app/api?username=Azeem48937&show_icons=true&theme=tokyonight"
    alt="GitHub Statistics"
  />
</p>

<p align="center">
  <img
    src="https://github-readme-stats.vercel.app/api/top-langs/?username=Azeem48937&layout=compact&theme=tokyonight"
    alt="Most Used Languages"
  />
</p>


# Asli-or-Nakli: Fake-Medicine Verification Platform 💊

## Project Overview

**Asli-or-Nakli** ("real or fake") checks whether a medicine is genuine. A buyer or pharmacist enters an item code, the details on the pack and bill, or a question in plain words. The system asks the manufacturer, distributor and vendor databases at the same time, searches public alerts and reports, and gives one verdict with the evidence behind it.

---

## Motivation

One database cannot prove that a medicine is genuine. The manufacturer knows what was made, the distributor knows what was shipped, and the shop knows what was sold. Each one uses its own column names and formats, and each has typing mistakes.

**Asli-or-Nakli** connects them without copying their data into one place:
- Each source stays an independent PostgreSQL server.
- A mediator queries them live and compares their answers.
- Mistyped codes are matched to the right item instead of being called fake.

---

## Key Features

1. **Item verification:** genuine, counterfeit, expired, unapproved, substandard batch or transport damage, with reasons.
2. **Noisy code matching:** `ITEM0O0041` is still found as `ITEM000041`.
3. **Federated context search:** each source follows its own foreign keys and returns only the rows related to the question.
4. **Document search:** 51 alerts, recalls and reports, searched by keywords and by meaning.
5. **Data cleansing:** a majority vote across the databases, and a fix script for each owner.
6. **AI-written answer (optional):** written by Claude when an API key is set, rule-based otherwise.

---

## Technical Stack

| Part | Technology |
|---|---|
| Databases | PostgreSQL (4 separate servers) |
| Integration | `postgres_fdw`, `dblink`, SQL / PL/pgSQL, own extension `asli_match` |
| App | Python, Streamlit, pandas |
| Document search | PostgreSQL full-text search + LSA embeddings (scikit-learn) |
| AI answer | Claude API (optional) |
| Deployment | Docker Compose, Caddy (HTTPS + login) |

---

## How It Works

```text
manufacturer ──┐
distributor ───┼──► mediator ──► app
vendor ────────┘        ▲
                    documents
```

1. **Ask:** the app sends the code or question to the mediator.
2. **Discover:** the mediator asks the three sources in parallel. Each source finds its own matching rows.
3. **Connect:** keys found in one source (a shop, a batch, a distributor) are used to ask the others again.
4. **Search documents:** the context found so far becomes the search terms.
5. **Decide:** rules turn the rows and documents into one verdict with its evidence.

---

## Repository Structure

| Folder | What it holds |
|---|---|
| `manufacturer/` | `manuf_db`: medicines, items, plants, batches, QC reports |
| `distributor/` | `distributor_db`: inventory, supplies, warehouses, shipments, temperature logs |
| `vendor/` | `vendor_db`: shop stock, sales, invoices, customer complaints |
| `mediator/` | `mediator_db`: foreign tables, matching, cleansing, federated search, document search |
| `common/` | Code installed on every source: the `asli_match` extension and the context engine |
| `app/` | Streamlit app, document loader, embedding model |
| `documents/` | The document corpus (`documents.json`) |
| `data/` | Data generator and noise catalogues |
| `tests/` | Smoke tests, test cases, scale test |
| `deploy/` | Docker Compose kit: 4 databases + app + Caddy |
| `docs/` | Detailed notes for each phase, prompts, demo runbook |
| `archive/` | Old versions, and the AI-generated code before our changes (shown on the app's *Prompt & code* page) |

Inside a database folder, `<name>_db.sql` is the starting dump and the numbered scripts build on it. `live_noise/` holds small demo edits.

---

## Run It

### With Docker (from database dumps)

```bash
cd deploy
cp .env.example .env     # set PG_MAJOR=18, the passwords, DOMAIN and the site login hash
# put manuf_db.dump, distributor_db.dump, vendor_db.dump, mediator_db.dump in deploy/dumps/
bash restore.sh
```

Open `https://<DOMAIN>` and log in with the site user. Only ports 80 and 443 are published. The databases can be reached only inside the Docker network.

### Only the app (databases already running)

```bash
cd app
pip install -r requirements.txt
export ASLI_DB_HOST=localhost ASLI_DB_PASSWORD=<password>
streamlit run gui.py
```

### Build the databases from the SQL files

Copy `common/asli_match/` into PostgreSQL first (`sudo bash common/asli_match/install_extension_linux.sh`). Then run the scripts in this order:

| Step | Database | Scripts |
|---|---|---|
| 1 | each one | its `*_db.sql` dump. In `mediator_db`, point the three foreign servers at your hosts |
| 2 | `manuf_db` | `manufacturer_02_noisy_records.sql` |
| 3 | `distributor_db` | `common/step1_context_columns.sql` (with `psql -v is_distributor=1`), `distributor_data.sql` |
| 4 | `vendor_db` | `common/step1_context_columns.sql`, `vendor_data.sql` |
| 5 | each source | `*_06_candidate_indexes.sql`, `common/asli_ctx_core.sql`, `*_07_tables.sql` |
| 6 | `mediator_db` | `mediator_01`, `mediator_data`, `02`, `06`, `03`, `05`, `07`, `03` again, `08` |
| 7 | app machine | `cd app && python phase3_index_documents.py` |

If you change `documents/documents.json`, run step 7 again. It updates the vectors in the mediator and `app/models/asli_lsa.joblib` together.

---

## Use Cases

- **Buyers:** check a medicine before using it.
- **Pharmacists:** check stock and supplier bills.
- **Manufacturers and distributors:** find wrong records and get a script to fix them.
- **Regulators:** see reported medicines and patterns across the supply chain.

---

The data is synthetic. Documents marked **[Demo]** are invented. The other documents summarise public sources and link to them.

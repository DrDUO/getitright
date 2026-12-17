# GetItRight architecture

This document explains how GetItRight is put together, how a scan travels through it, and the choices that keep it fast, safe and easy to host.

## 1. Design goals

| Goal | How the design answers it |
|---|---|
| **Run on modest hosting** | Scans run in short HTTP requests that fit shared-hosting time limits. There is no queue server, cache server or build step. |
| **Cost nothing to operate the search** | Only free online sources are used, and none needs a credit card. Keys for optional sources are accepted but never required. |
| **Be explainable** | Every highlight has a source. The report states which sources answered and which failed. |
| **Be fair** | A person's own earlier work is not used against them by default. |
| **Be easy to administer** | A dashboard, health tests for every source, settings without file editing, and a database that upgrades itself. |
| **Be safe by default** | Prepared SQL, form tokens, rate-limited sign-in, and uploaded files are never executed. |

## 2. The framework

![Framework](images/preview/01-framework-3d.png)

*Full size: [images/01-framework-3d.png](images/01-framework-3d.png)*

The framework has five layers. A layer only uses the layer beneath it, which keeps changes local.

| Layer | Modules | Responsibility |
|---|---|---|
| **Experience** | Scan and AI check, grammar corrector, PDF converter, text reader, credits and history, admin console | The pages people use |
| **Services** | Credit wallet, text extractor, report builder (highlighting and PDF), e-mail sender, source registry | Shared building blocks used by several pages |
| **Engines** | Scanner, matcher, local index, AI detector, grammar engine, to-PDF engine | The decisions: copied or not, machine-like or not, correct or not |
| **Core** | Configuration, database access, HTTP client, authentication and roles, CSRF protection, schema migrator | The foundation every other layer stands on |
| **Data** | MySQL tables, fingerprint index, repository copies, import folder, search cache, logs and settings | Everything that is stored |

The colours in the Engines layer are the same colours the report uses: red for copied text, amber for reworded text, violet for AI-style text.

## 3. System architecture

![System architecture](images/preview/02-architecture-3d.png)

*Full size: [images/02-architecture-3d.png](images/02-architecture-3d.png)*

| Component | Role |
|---|---|
| **User and admin browsers** | Talk to the site over HTTPS. The interface is server-rendered pages with a small amount of vanilla JavaScript. |
| **Web server (Apache and PHP 8.1+)** | Hosts the user pages, the report and PDF output, and the admin console. |
| **Scan engine** | Scanner, matcher, local index, AI detector, grammar engine and the to-PDF engine. |
| **Online sources** | Free encyclopedias, textbooks, scholarly databases, books and web search. Queried in parallel with cURL multi and PHP Fibers. |
| **MySQL or MariaDB** | Users, scans, credits, payments and the fingerprint index. |
| **File storage** | Repository copies of documents, the import folder, the search cache, logs and saved settings. |

**Deployment.** The same package runs on shared hosting (cPanel), on a local machine (WAMP or XAMPP), or on any host that offers PHP 8.1+ and MySQL or MariaDB. A three-screen installer creates the database and the first admin.

## 4. Anatomy of a scan

![Scan pipeline](images/preview/03-scan-pipeline-3d.png)

*Full size: [images/03-scan-pipeline-3d.png](images/03-scan-pipeline-3d.png)*

A scan is split into three stages, each short enough for a single web request. The browser calls them one after another and shows a progress bar.

### Stage 1: start
1. The text is normalised and split into sentences. Each sentence keeps its exact byte position, so the report can highlight the original text precisely.
2. The original text is stored with the scan.
3. The document is compared with the **local repository**: earlier submissions and imported files. This is fast, so it happens first.

### Stage 2: step (repeated)
1. Sentences not yet matched are queued. For each one, two searches are built: an exact-phrase search from a seven-word run in the middle of the sentence, and a keyword search from its rarest words.
2. A small batch of sentences is searched per request (two by default), up to 30 sentences per scan, each across every enabled source in parallel. Sentences are chosen evenly across the document so the whole text is sampled.
3. Search results are cached for 72 hours by default, so repeated scans are faster and gentler on the free sources.

### Stage 3: finish
1. A style analysis estimates how machine-like each passage reads.
2. Final rates are calculated and the results are stored.
3. The document is added to the local index, so future scans can match against it.

### How a sentence is judged

| Verdict | Test | Default threshold |
|---|---|---|
| **Copied** | Words in the same order. Longest-common-subsequence ratio and shingle containment. | overlap of 0.80 or more |
| **Reworded** | Same content words in a different arrangement. Cosine and Jaccard similarity on word stems, order ignored. | cosine 0.62 and overlap 0.45 |
| **Unique** | No meaningful match | |

Sentences shorter than six words are not judged. The similarity risk band is low below 15 percent, moderate from 15 percent, and high from 40 percent. All of these values can be changed on the admin Settings page.

### How the local repository stays fast
Each document is turned into fingerprints: every run of four words becomes a number. A new scan looks up its own fingerprints in the index and ranks earlier documents by how many they share. Two controls keep this quick as the repository grows:

- **Rare fingerprints only.** Phrases found in more than 150 earlier documents carry little evidence of copying and are the slowest to look up, so they are skipped. The limit is adjustable.
- **Index depth.** Imported files can be fingerprinted at Light, Standard or Full depth. Standard keeps a quarter of the phrase fingerprints, Light a sixteenth, and Full keeps all of them plus word-stem fingerprints. An administrator can rebuild the index at a different depth at any time. Only fingerprint rows change; files and records are never deleted.

### The AI estimate
The built-in detector is offline and stylometric. It looks at variation in sentence length, formulaic transition phrases, the absence of a personal voice, repeated sentence openers and word length. It returns a score from 0 to 100 and is a **heuristic, not proof**. An optional Hugging Face model can add a second opinion, and if it is unavailable the local score is used. Passages at 35 or above are shown as possibly AI, and 60 or above as likely AI.

## 5. Data model

| Table | Purpose |
|---|---|
| `user` | Accounts: name, e-mail, type (student, lecturer, researcher, writer, other), status |
| `admin` | Administrator accounts, suspension flag, forced password change flag. Admin id 1 is the super admin |
| `scanned_record` | One row per scan: rates, counts, the stored report as JSON, and the file path |
| `scan_fingerprints` | The phrase and stem fingerprints used for local matching |
| `price_plan` | What a credit buys and costs, per service |
| `my_credit` | Each user's credit balance per service |
| `payment_record` | Payment proofs with upload date, decision and decision date |
| `payment` | Earlier gateway payments |
| `credit_log` | Every credit given or removed by an admin, with the reason and the new balance |
| `usage_log` | Credits spent per service |
| `grammar_record`, `conversion_record`, `text_reader_record` | History of the other tools |
| `login_attempts` | Used to rate-limit sign-in |

Uploaded documents, repository copies, the import folder, the search cache, logs and saved settings live in a protected storage folder that the web server refuses to serve.

## 6. Configuration model

Settings are read in three layers, and a later layer overrides an earlier one.

1. **Built-in defaults** that ship with the application.
2. **A local file** for values that belong to one installation, such as the database login and keys.
3. **Saved settings** written by the admin Settings page. They override the local file, and *Reset to defaults* removes them.

The Settings page covers risk bands, AI flag levels, matching sensitivity, scan behaviour, limits, web access, which online sources are on, and the access keys for optional sources.

## 7. Security model

| Area | Measure |
|---|---|
| **Database** | Prepared statements for every query |
| **Forms and requests** | A token on every state-changing request |
| **Passwords** | Modern one-way hashing. Passwords from an older scheme are upgraded when the person next signs in |
| **Sign-in** | Rate-limited per e-mail and address. Session identifiers are regenerated on sign-in |
| **Uploads** | Text is extracted without executing or including the file. The converter removes scripts, frames and remote images |
| **Admin roles** | Admin id 1 is the super admin and the only account that can add, suspend or reset other admins. A suspended admin is signed out on the next request. A generated password must be replaced at first sign-in |
| **Credit changes** | Manual credit changes are transactional, can never take a balance below zero, and are written to an audit log |
| **Storage** | The storage folder is denied to direct web access |
| **Output** | Everything shown is escaped |

## 8. Performance and reliability

- Short, resumable requests instead of one long job.
- Parallel online queries, so adding a source adds little time.
- A 72-hour search cache.
- A capped fingerprint lookup so the repository can grow without scans slowing down.
- Stored reports, so opening a report or building its PDF never repeats the scan.
- Source failures are counted and shown rather than hidden.

## 9. Operations

| Tool | What it does |
|---|---|
| **Sources and health** | Tests every online source live from the server and shows the exact reason when one fails |
| **Import old files** | Adds earlier submissions to the index at a chosen depth. Resumable. Can be run again at a different depth |
| **Scan history** | Browse by month and year, filter by user or risk, export CSV, open a scan, download its PDF |
| **Analytics** | Similarity and AI distributions, busiest hours, document length, user types, revenue and sign-ups, where matches come from, source reliability |
| **Settings** | Change thresholds, limits and sources without editing files |
| **Diagnostic script** | A command-line check of the online sources and the AI detector |
| **Test suite** | Automated checks for the engine, the importer, the sources and the account rules |
| **Self-upgrading schema** | New versions add the columns, tables and indexes they need the first time they load |

## 10. Extension points

- **Add a source.** Write one small class that turns a query into a list of title, link and text, and register it. The report, the health test and the settings page pick it up.
- **Add a service.** Add a price plan and a page that charges credits through the wallet.
- **Change what counts as a match.** Thresholds are settings, not code.

## 11. Known limits

- Scanned PDFs and images are not read because OCR is not included.
- The AI score is an estimate.
- Online coverage depends on free sources that can be rate-limited or unavailable.
- The interface is in English.
- Scans run while the user waits. A background queue would remove that, and is a natural next step.

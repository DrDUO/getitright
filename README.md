# GetItRight

**Plagiarism, paraphrase and AI-content checking, with grammar, PDF and reading tools, built to run on ordinary web hosting.**

![A student checking a chapter in GetItRight](docs/images/preview/04-ui-user-scan-3d.png)

> **About this repository.** It holds the documentation and design material for GetItRight: the overview, the architecture, the feature analysis and the presentation images. The application source code is not part of this repository.

---

## What GetItRight is

GetItRight is a web application that tells a writer, and the person who marks or reviews their work, how original a document is. A user pastes text or uploads a file, and usually in under a minute gets a highlighted report that shows:

- **Copied text**: the same words in the same order as another source.
- **Reworded text**: the same content words in a different arrangement.
- **AI-style text**: passages that read as machine-written. This is an estimate, never proof.
- **A link to every source** that was matched, so the result can be checked by a person.

Around that core sit a grammar corrector, a document-to-PDF converter, a text reader, a credit wallet, and a full administration console.

It is designed for places where hosting is modest and budgets are tight: it needs no command line, no paid search API and no queue or cache server.

## Who uses it

| Role | What they do |
|---|---|
| **Students, lecturers, researchers, writers** | Scan documents, correct grammar, convert files to PDF, listen to text, buy and spend credits, keep a history of reports |
| **Administrators** | Watch activity on a dashboard, review payments, give or remove credit, manage users, tune the detection settings, check that every online source is working, import old files |
| **Super admin** | Everything above, plus adding, suspending and resetting other administrators |

## What makes it different

1. **It checks three kinds of evidence together.** Your own growing repository of earlier submissions, more than twenty free online source connectors, and a writing-style analysis.
2. **No paid search service is needed.** Sixteen online sources are on by default and none needs a credit card.
3. **The report is honest about its own reach.** It shows which sources answered and which failed, and states how many sentences were searched online, so a clean result is never mistaken for a complete one.
4. **Every highlight can be verified.** Matched text links to the page it came from.
5. **Rewording is caught, not just copy-and-paste.** Content words are compared in any order, so a lightly edited copy is still found.
6. **Fairness is built in.** A person's own earlier scans are skipped by default, and imported files named with a user id never match the same person.
7. **It runs on shared hosting.** Scans run in short steps, the installer has three screens, and the database upgrades itself when a new version is loaded.
8. **The index depth is a dial you control.** Light, Standard or Full, and an administrator can rebuild the index at a different depth without deleting any file.
9. **Operations are visible.** Per-source health tests, scan history by month and year, analytics, an audit log of credit changes, and settings that need no file editing.

The full analysis is in [docs/FEATURES.md](docs/FEATURES.md).

## A look inside

### The user's screen
A student scans a literature review. Floating layers show the live progress, the originality result and the highlighted document.

![User interface](docs/images/preview/04-ui-user-scan-3d.png)

### The administrator's screen
An administrator chooses the index depth, runs the import, and can run it again at another depth.

![Admin interface](docs/images/preview/05-ui-admin-import-3d.png)

### The framework
Five layers, each one using only the layer beneath it.

![Framework](docs/images/preview/01-framework-3d.png)

### The system architecture
A browser, PHP pages, the scan engine, MySQL and files, and a cluster of free online sources queried in parallel.

![Architecture](docs/images/preview/02-architecture-3d.png)

### Anatomy of a scan
Seven stations from submission to report.

![Scan pipeline](docs/images/preview/03-scan-pipeline-3d.png)

Full-resolution versions (3840 x 2160, suitable for slides and print) are in [docs/images](docs/images).

## How a scan works

1. **Submit.** Paste text or upload DOCX, PDF, ODT, RTF, TXT, HTML, CSV or MD.
2. **Prepare.** The text is extracted safely and split into sentences that keep their exact positions.
3. **Repository.** The document is compared with every earlier submission and imported file first, using phrase fingerprints.
4. **Web sources.** Sentences that are still unmatched are searched in all enabled online sources at once, a few per request.
5. **Classify.** Each sentence is judged copied, reworded or unique.
6. **AI estimate.** A style analysis scores how machine-like each passage reads.
7. **Report.** A highlighted report with every source, downloadable as PDF. The document then joins the repository index.

Details and thresholds are in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## At a glance

| | |
|---|---|
| **Application type** | Server-side web application, no build step |
| **Language and runtime** | PHP 8.1 or newer, vanilla JavaScript |
| **Database** | MySQL or MariaDB |
| **Documents accepted** | TXT, DOCX, ODT, PDF (text-based), RTF, HTML, CSV, Markdown |
| **Online sources** | 22 connectors, 16 on by default (encyclopedias, textbooks, scholarly databases, books, general web) |
| **Detection levels** | Copied, reworded, AI-style, with a similarity risk band (low, moderate, high) |
| **Outputs** | Interactive report and branded PDF |
| **Money model** | Prepaid credits, priced per service, bought by payment proof and approved by an admin |
| **Hosting** | Shared hosting (cPanel), localhost (WAMP, XAMPP), or any PHP 8.1+ host |
| **Interface language** | English |

## Documentation

| Document | What is in it |
|---|---|
| [docs/FEATURES.md](docs/FEATURES.md) | What GetItRight is, who it serves, every module, and the unique features |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Framework layers, system architecture, scan pipeline, data model, security and operations |
| [docs/PRESENTATION.md](docs/PRESENTATION.md) | A ready-made slide outline for an international audience, mapped to the images |
| [docs/images](docs/images) | The five 3D design images, full size and web previews |

## Honest limits

- The AI score is a **style estimate**. It must never be used alone to accuse anyone.
- Scanned PDFs and images need OCR, which is not included. Only text-based PDFs can be read.
- Old binary Office files (.doc, .xls, .ppt) cannot be converted to PDF.
- Online coverage depends on free sources. Some are rate-limited or block servers at times, and the report says so when that happens.
- A similarity score is a pointer for a human reader, not a verdict.

---

&copy; GetItRight. Documentation and design images in this repository are provided for presentation and reference.

# Presentation guide

A ready-made outline for presenting GetItRight to an international audience: funders, partners, universities or technical reviewers. Each slide names the image to use. Full-size images (3840 x 2160) are in [images](images) and work directly on a 16:9 slide.

## The one-sentence pitch

> GetItRight checks a document against your own repository, more than twenty free online sources and the style of the writing, and shows the evidence, so a person can judge it.

## Slide outline (about 12 minutes)

| # | Slide | Message | Image |
|---|---|---|---|
| 1 | **Title** | GetItRight: originality checking you can run and afford | Logo and `04-ui-user-scan-3d.png` |
| 2 | **The problem** | Checkers are costly, opaque, and compare against one kind of source | None. Use three short bullets from [FEATURES.md](FEATURES.md), section 2 |
| 3 | **What it does** | Copied, reworded and AI-style text, each with a link to its source | `04-ui-user-scan-3d.png` |
| 4 | **How a scan works** | Seven stations from submission to report | `03-scan-pipeline-3d.png` |
| 5 | **What is under the hood** | Five layers, engines in the middle | `01-framework-3d.png` |
| 6 | **System architecture** | Browser, PHP, engine, MySQL and files, and free sources queried in parallel | `02-architecture-3d.png` |
| 7 | **Running the service** | An admin console with analytics, health tests and settings | `05-ui-admin-import-3d.png` |
| 8 | **Trust and fairness** | Reach is disclosed, own work is skipped, the AI score is labelled an estimate | Text only |
| 9 | **Cost and hosting** | Free sources, ordinary hosting, no extra servers | Table from the README, "At a glance" |
| 10 | **Roadmap** | Background scanning, citation exclusion, institution accounts, payment automation | List from [FEATURES.md](FEATURES.md), section 8 |
| 11 | **Close** | Ask: pilots, partners, feedback | Logo |

## Talking points by slide

**Slide 3. What it does.** Point at the three colours: red is copied, amber is reworded, violet is AI-style. Explain that the report links to the page each match came from, so the reader can check it.

**Slide 4. How a scan works.** The repository is checked first because it is fast. The web comes second, a few sentences at a time, which is what drives the progress bar. The style analysis comes last, and the finished document joins the repository.

**Slide 5. Framework.** Each layer only uses the one beneath it. The colourful modules in the Engines layer are where every decision is made.

**Slide 6. Architecture.** Stress what is missing: no queue server, no cache server, no build step. MySQL and the file system hold all the state. The parallel arrow is why adding a source adds little time.

**Slide 7. Operations.** Show the depth choice. An administrator can rebuild the index at a different depth without deleting a file. Mention the source health test, which says exactly why a source is failing.

**Slide 8. Trust.** Say plainly that a similarity score is a pointer for a human reader, and that the AI score is an estimate and should never be used alone.

## Questions to expect

| Question | Short answer |
|---|---|
| Can it detect AI writing reliably? | It estimates style. No tool can prove authorship, so the score is labelled an estimate and is meant to support a conversation, not an accusation. |
| What does it cost to run? | The online sources are free. The cost is hosting and the database. |
| Does it work with scanned documents? | Not yet. Text-based PDFs, DOCX, ODT, RTF, TXT, HTML, CSV and Markdown are supported. OCR is not included. |
| What if an online source is down? | The scan still completes. The report shows which sources failed, so the limits of the check are clear. |
| Can we use our own documents as a source? | Yes. Finished scans join the repository, and old files can be imported in bulk at a chosen depth. |
| Is a student matched against their own earlier work? | Not by default. |
| Can it scale? | The local lookup ignores very common phrases so it stays fast as the repository grows, and the index depth can be chosen. A background queue is the next step for heavy use. |
| Which languages? | The interface and the grammar engine are English. |

## Image captions for slides and papers

- **Figure 1.** The GetItRight framework: five layers from data to experience.
- **Figure 2.** System architecture: browsers, PHP pages, the scan engine, MySQL and files, and parallel queries to free online sources.
- **Figure 3.** Anatomy of a scan: submit, prepare, repository, web sources, classify, AI estimate and report.
- **Figure 4.** The user view: a student checks a chapter and reads the result.
- **Figure 5.** The admin view: choosing the index depth and running an import.

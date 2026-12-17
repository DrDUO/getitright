# GetItRight: what it is and what makes it unique

## 1. Summary

GetItRight is a web application for checking the originality of written work. It answers three questions about a document:

1. **Was any of it copied?** Text that matches another source word for word.
2. **Was any of it reworded?** Text that keeps another source's content words but rearranges them.
3. **Does any of it read as machine-written?** An estimate based on writing style.

It then shows the answers on the document itself, with a link to every source, and offers the same report as a branded PDF. Around that core it provides a grammar corrector, a document-to-PDF converter, a text reader, a prepaid credit wallet, and an administration console for running the service.

## 2. The problem it addresses

Checking originality is expensive and awkward for many institutions and individuals:

- Commercial checkers charge per document or per seat, often in foreign currency.
- Many tools compare only against their own database, or only against the web, but not both.
- Results are a single score with little evidence, which makes them hard to trust or to discuss with a student.
- Self-hosted tools can be hard to install and heavy to run.

GetItRight takes the opposite approach: free sources, visible evidence, a repository that grows with use, and an installation that works on ordinary hosting.

## 3. Who it serves

| Audience | Use |
|---|---|
| **Students** | Check a chapter before submitting it, fix problems, and keep proof of the check |
| **Lecturers and reviewers** | Review a submission with the evidence in front of them |
| **Researchers and writers** | Check manuscripts, reports and articles, and correct the grammar |
| **Institutions and service operators** | Run the service for many people, charge for credits, and keep control of cost and quality |

## 4. The modules

### 4.1 Plagiarism and AI checker
- Paste text or upload TXT, DOCX, ODT, PDF (text-based), RTF, HTML, CSV or Markdown.
- Live progress through five stages: prepare, repository, web sources, AI analysis, report.
- Report with four gauges (plagiarized, paraphrased, unique, AI content), a similarity risk band, a highlighted document, a sentence-by-sentence table, and a list of matched sources with a verify link.
- Source status badges show which online sources answered, so the reach of the check is clear.
- Branded PDF of the report.

### 4.2 Grammar corrector
- Finds grammar, spelling, punctuation and style issues and explains the rule behind each one.
- Uses the online LanguageTool service when it is reachable and always adds the built-in offline engine, which checks tense and verb agreement with clause-aware rules. If the online service is busy, the offline engine carries on alone.
- The user chooses which suggestions to apply.

### 4.3 PDF converter
- Converts images, text, Markdown, CSV, HTML, DOCX and ODT into a well-structured PDF.
- Page size, orientation, margins and branding are options. Several files can be merged.
- Scripts, frames and remote images are removed from HTML before conversion.

### 4.4 Text reader
- Reads a document aloud in the browser, with a choice of accent, gender and voice, using the voices the person's own device provides.

### 4.5 Wallet and credits
- Each service is priced separately, in words or pages per credit.
- A user buys credit by uploading a proof of payment. An administrator approves or declines it, and the dates of upload and decision are recorded.
- Administrators can also give or remove credit with a reason, and every change is logged.

### 4.6 History and reports
- Every scan is kept with its full report. A report can be reopened or downloaded as PDF at any time without repeating the scan.

### 4.7 Administration console
A dashboard with a left navigation bar:

| Page | What it gives the administrator |
|---|---|
| **Overview** | Scans, words checked, similarity, revenue, users, a 30-day trend, risk mix, top users, latest scans, pending proofs, system status |
| **Analytics** | Similarity and AI distributions, busiest hours, document length, user types, revenue and sign-ups, where matches come from, source reliability |
| **Scan history** | Current month and year by default, search by month and year, filters, CSV export, scan details, PDF download |
| **Users** | Search, activate, suspend, and give or remove credit |
| **Payments** | Search and filter proofs with upload and decision dates, approve or decline |
| **Credit log** | Every manual credit change with who, when and why |
| **Prices** | Words or pages per credit and the price of a credit |
| **Sources and health** | Live test of every online source from the server |
| **Settings** | Thresholds, limits, sources and keys without editing files |
| **Import old files** | Add earlier submissions to the index, and rebuild it at a different depth |
| **Admin accounts** | Super admin only: add, suspend and reset other administrators |
| **My profile** | Change name and password |

## 5. Unique features

### 1. Three kinds of evidence in one scan
The repository of earlier submissions, more than twenty free online sources, and a writing-style analysis are combined into one report. Many tools offer only one or two of these.

### 2. No paid search service
Sixteen online sources are on by default and none needs a credit card. Optional keys, for sources that offer a free tier with a key, can be added from the Settings page. This keeps the running cost of the search at zero.

### 3. Reports that show their own reach
The report lists each source with the number of searches it answered, and says how many sentences were searched online. If a source failed or the web was unreachable, the report says so. A clean result is therefore never presented as a complete check when it is not.

### 4. Evidence you can follow
Each match carries a link to the page it came from. A reader can open it and decide for themselves.

### 5. Rewording is detected
Besides ordered matches, the engine compares content words regardless of order, so a lightly edited copy is still found. Reworded text is highlighted separately from copied text.

### 6. An honest AI estimate
The AI score is labelled an estimate throughout. The offline detector explains itself in terms of writing style, and a stronger highlight is reserved for the highest scores. An optional hosted model can add a second opinion, and the product works fully without it.

### 7. Fair by default
A user's own earlier scans are skipped, so reusing one's own work is not flagged. Imported files named with a user id are never matched against the same person.

### 8. A repository that grows
Every finished scan joins the local index. Old files can be imported in bulk, so earlier work is checked from the first day.

### 9. A dial for the index
Light, Standard and Full depths trade database size against sensitivity. The depth can be changed later: an administrator rebuilds the index at the new depth in one guided flow, and no file or record is deleted.

### 10. Fast as the repository grows
Very common phrases are ignored in the local lookup, because they carry little evidence and cost the most time. The limit is a setting.

### 11. Built for modest hosting
Scans run in short steps, sources are queried in parallel, results are cached, and the installer has three screens. The database upgrades itself when a new version is loaded.

### 12. Operations without a developer
The administrator can test each source, see which is failing and why, switch sources and thresholds from a settings page, browse scan history by month, and export it.

### 13. Accountable money handling
Prices are per service, payments are approved by a person with the date recorded, and manual credit changes are transactional, cannot go below zero and are logged with a reason.

### 14. Role-based administration
Admin id 1 is the super admin who creates, suspends and resets other administrators. New administrators receive a generated password and must choose their own before doing anything else.

### 15. One look, online and in print
The PDF report is built from the same stored data as the online report, so what a person sees and what they hand in always agree.

## 6. How a result should be used

The report is an aid to judgement. A high similarity score points a person to passages worth reading; it does not decide whether the writer acted wrongly. Quoted and properly cited text can match, common phrases can match, and the AI score is only an estimate of style.

## 7. Limits

- Scanned documents and images need OCR, which is not included.
- Old binary Office files (.doc, .xls, .ppt) cannot be converted to PDF.
- Free online sources can be rate-limited or unavailable. The report records this.
- The interface is in English.

## 8. Roadmap candidates

These are ideas under consideration, not commitments:

- Background scanning with a notification when a report is ready.
- Exclusion of quoted and cited text and reference lists from the similarity score.
- Institution accounts with a shared credit pool.
- Automatic payment confirmation through a payment gateway.
- Two-factor sign-in for administrators.
- Scheduled database backups from the admin console.

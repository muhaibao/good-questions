# Sources opened for 2026-11-30-biz-bank-deposits

## Quoted (verbatim excerpts used in the answer)

| URL | What was opened | Quoted? |
|-----|-----------------|---------|
| https://www.bankofengland.co.uk/-/media/boe/files/quarterly-bulletin/2014/money-creation-in-the-modern-economy.pdf | Official Bank of England PDF of McLeay, Radia & Thomas, “Money creation in the modern economy,” *Quarterly Bulletin* 2014 Q1, pp. 14–27. HTTP 200, `Content-Type: application/pdf`, 229,146 bytes. Extracted with `pdftotext -layout`. Authors’ line: “of the Bank’s Monetary Analysis Directorate.” | Yes: Overview sentence on p. 14 (“Whenever a bank makes a loan… thereby creating new money.”); the textbook-multiplier sentence on p. 15; the p. 18 paragraph on attracting new deposits, other liabilities, and “attracting and retaining some kind of funds.” Other mechanism claims (reserves not a binding constraint; liquidity risk; profits) were paraphrased from pp. 14–18. |

## Opened, used for paraphrase or metadata, not quoted

| URL | Notes |
|-----|--------|
| https://www.bankofengland.co.uk/quarterly-bulletin/2014/q1/money-creation-in-the-modern-economy | Official HTML landing page, HTTP 200. Used to confirm the canonical PDF path and the existence of the companion article. |
| https://www.bankofengland.co.uk/-/media/boe/files/quarterly-bulletin/2014/money-in-the-modern-economy-an-introduction.pdf | Companion piece, “Money in the modern economy: an introduction,” same issue. HTTP 200, valid PDF, 607,259 bytes. Opened and checked; it is an overview of types of money. The draft’s arguments and quotations are taken from the topical “Money creation” article, not from this companion. |
| https://api.stackexchange.com/2.3/questions/39242?site=economics&filter=withbody | Official Stack Exchange API, HTTP 200. Confirmed `question_id` 39242, title “Why do banks take deposits if they do not need them to make loans?”, `owner.display_name` Flux, creation date 2020-08-16, score 27, 14 answers. The public URL remains the `source_url`. Forum answers were read via the answers API (next row) for orientation only and were **not** quoted as scholarly evidence. |
| https://api.stackexchange.com/2.3/questions/39242/answers?site=economics&filter=withbody&sort=votes | Official API, HTTP 200, 14 answers. Highest-voted answers (including one that already quotes the BoE deposits/reserves passage) were used only to see how the thread framed the question; all scholarly claims and quotations come from the opened BoE PDF. |

## Failed or discarded

| URL | Result |
|-----|--------|
| A standalone textbook chapter PDF (Mankiw, Mishkin, or similar) stating the money-multiplier / loanable-funds view in the textbook’s own words | Not opened this run. The textbook view is presented only as it is restated in the opened BoE article, and the draft says so. |
| Other central-bank explainers (Bundesbank, Fed, Riksbank) | Not needed once the BoE paper was in hand; not opened. |
| Direct HTML fetch of https://economics.stackexchange.com/questions/39242/... | Not required; identity and body were confirmed via the official API. (The brief notes that SE HTML is often Cloudflare-blocked.) |

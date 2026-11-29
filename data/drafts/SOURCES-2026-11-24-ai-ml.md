# Sources opened for 2026-11-24-ai-ml

## Quoted (verbatim excerpts used in the answer)

| URL | What was opened | Quoted? |
|-----|-----------------|---------|
| https://www-formal.stanford.edu/jmc/history/dartmouth/dartmouth.html | McCarthy-hosted HTML of J. McCarthy, M. L. Minsky, N. Rochester, C. E. Shannon, “A Proposal for the Dartmouth Summer Research Project on Artificial Intelligence,” August 31, 1955. HTTP 200, 33,766 bytes. Affiliations on the title block: Dartmouth College; Harvard University; I.B.M. Corporation; Bell Telephone Laboratories. | Yes: the opening conjecture sentence beginning “The study is to proceed on the basis of the conjecture…”. |
| https://www-formal.stanford.edu/jmc/whatisai/node1.html | John McCarthy, “What is Artificial Intelligence?”, Basic Questions page, revised November 12, 2007. HTTP 200. Header: Computer Science Department, Stanford University. | Yes: the answer to “What is artificial intelligence?” beginning “It is the science and engineering of making intelligent machines…”. |
| https://www.cs.cmu.edu/~tom/files/MachineLearningTomMitchell.pdf | Tom M. Mitchell, *Machine Learning* (McGraw-Hill, 1997), full book PDF posted on the author’s CMU page. HTTP 200, 421 pages, 60,363,034 bytes. Extracted pp. 1–25 with `pdftotext`. Preface thanks colleagues at Carnegie Mellon; no formal job title was taken from these pages. | Yes: the boxed Definition in §1.1, printed p. 2. The preface characterization of the field was paraphrased, not block-quoted. |
| https://aima.cs.berkeley.edu/4th-ed/pdfs/newchap01.pdf | Official author-posted Chapter 1 of Russell & Norvig, *Artificial Intelligence: A Modern Approach*, 4th ed. HTTP 200, 31 pages. Edition, 2021 copyright and ISBN 9780134610993 were confirmed from the also-opened front-matter PDF. | Yes: the sentence defining a rational agent on p. 4, and the opening of §1.1 on p. 1 about eight textbook definitions and two dimensions. The four-category table (Figure 1.1, p. 2), the “name itself was coined in 1956” sentence (p. 1), the list of Turing-test capabilities including machine learning (p. 3), and the Dartmouth 1956 narrative (p. 17) were used in paraphrase. |
| https://www.cs.virginia.edu/~evans/greatworks/samuel1959.pdf | Publicly posted reprint of Arthur L. Samuel, “Some Studies in Machine Learning Using the Game of Checkers.” HTTP 200, 20 pages (scan). First-page image was read directly. Footer: “Originally published in IBM Journal, Vol. 3, No. 3, July, 1959.” Reprint pagination begins at p. 535 of a collection whose even headers read “Improving the Efficiency of a Problem Solver.” The IBM Journal original issue was not opened. | The abstract and the introduction sentence “Programming computers to learn from experience should eventually eliminate the need for much of this detailed programming effort.” were read from the page image and used in paraphrase in the summary and milestone (not as a block quotation, to avoid mixing reprint typography with a claimed journal-page locator). |

## Opened, used for paraphrase or metadata, not quoted

| URL | Notes |
|-----|--------|
| https://ai.stackexchange.com/questions/35/what-is-the-difference-between-artificial-intelligence-and-machine-learning | Canonical question URL (used as `source_url`). Simple curl/urllib from this environment returned HTTP 403. Identity was confirmed via the official Stack Exchange API: https://api.stackexchange.com/2.3/questions/35?site=ai&filter=withbody (HTTP 200). `display_name`: interlucid; `title` matches; `creation_date` 2016-08-02. A WebFetch of the HTML also succeeded and was used only to confirm the question body, not as a scholarly source. |
| https://www-formal.stanford.edu/jmc/whatisai.html and node2–node6 | Table of contents / other sections of the same 2007 essay, and the 12-Jul-1998 index page stating “John McCarthy, Professor of Computer Science, Stanford University.” Used for identity and to confirm the essay does not offer a single official definition of intelligence. |
| https://aima.cs.berkeley.edu/~russell/aima/newchap00.pdf | Author-posted front matter, HTTP 200, 18 pages. Used to confirm 4th edition, Pearson 2021, ISBN. |
| https://archive.computerhistory.org/resources/access/text/2023/06/102720392-05-01-acc.pdf | Computer History Museum scan of the 1955 Dartmouth proposal (19 pages, HTTP 200, 3,404,032 bytes). Downloaded and checked as a valid PDF; quotations were taken from the McCarthy HTML transcription, not from this scan’s OCR. |
| https://aaai.org/about-aaai/ | AAAI “About” page, HTTP 200. No formal definition of AI was taken from it. |

## Failed or discarded

| URL | Result |
|-----|--------|
| https://aaai.org/about-aaai/what-is-ai/ | HTTP 404. No AAAI official definition page was opened. |
| https://doi.org/10.1147/rd.33.0210 and the IEEE Xplore landing for Samuel 1959 | DOI resolved toward IEEE Xplore and returned HTTP 500 to this environment. The official journal PDF was not opened; the publicly posted reprint above was used instead, and original journal pagination (sometimes given as 211–229) was not used as a locator. |
| http://jmc.stanford.edu/articles/dartmouth.html and http://jmc.stanford.edu/articles/whatisai.html | HTTP 500, empty body. The www-formal.stanford.edu copies were used instead. |
| https://doi.org/10.1609/aimag.v27i4.1904 and https://ojs.aaai.org/aimagazine/index.php/aimagazine/article/view/1904 | AI Magazine reprint of the Dartmouth proposal: DOI fetch 500; OJS page returned a bot-check HTML (7,096 bytes). Not used. |
| ISO / IEEE official definition pages | Not located and not opened this run. The draft explicitly says so and does not invent a standards-body definition. |

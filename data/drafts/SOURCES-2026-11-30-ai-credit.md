# Sources opened for 2026-11-30-ai-credit

## Quoted (verbatim excerpts used in the answer)

| URL | What was opened | Quoted? |
|-----|-----------------|---------|
| https://www.mit.edu/~kepner/Academic-ML-Papers/Ancient/Minsky1960.pdf | Marvin Minsky, “Steps Toward Artificial Intelligence,” reprint from *Proceedings of the IRE* 49(1), January 1961, pp. 8–30. HTTP 200, `application/pdf`, 24 pages (cover + article). Extracted with `pdftotext`; quotes checked against rendered page images of journal pp. 20–21. Affiliation footnote read from the opening pages (Dept. of Mathematics and Computation Center, Res. Lab. of Electronics, M.I.T.). | Yes: the opening of §D on p. 20 (chess/program, “how can we assign credit… among the multitude of decisions?”); the hierarchical/subroutine sentence on p. 21. The “one-millionth of the credit” thought experiment on p. 20 was paraphrased, not separately quoted. |
| https://web.archive.org/web/20200609035745id_/http://incompleteideas.net/book/RLbook2020.pdf | Richard S. Sutton & Andrew G. Barto, *Reinforcement Learning: An Introduction*, 2nd ed., MIT Press, 2018 (copyright line 2018, 2020). Official author PDF as captured by the Internet Archive on 2020-06-09 (the live incompleteideas.net URLs returned HTTP 500 this run). Valid PDF, 548 pages. Extracted with `pdftotext`. | Yes: the tic-tac-toe credit paragraph on p. 11; “Eligibility traces are one of the basic mechanisms of reinforcement learning” on p. 287; the “structural version of the credit assignment problem” sentence on p. 386. Holland’s bucket-brigade remark on p. 19 was paraphrased. Preface acknowledgements (Alberta / NSERC / DeepMind support) were used only for cautious identity notes, not quoted. |

## Opened, used for paraphrase or metadata, not quoted

| URL | Notes |
|-----|--------|
| https://api.stackexchange.com/2.3/questions/12908?site=ai&filter=withbody and `.../questions/12908/answers?site=ai&filter=withbody&sort=votes` | Official API used to confirm the question, the public URL, and the display name **nbro** (asker and sole accepted answer). The box IP was throttled earlier; these calls succeeded via WebFetch. The public HTML URL remains the `source_url`. The answer’s discussion of Minsky and of a “structural CAP” was used only as a pointer to primary sources, not as a quoted authority. |
| https://ai.stackexchange.com/questions/12908/what-is-the-credit-assignment-problem | Public question page (WebFetch). Author display name matches the API. |
| https://courses.csail.mit.edu/6.803/pdf/steps.pdf | Another legal MIT/CSAIL posting of the same Minsky paper (HTTP 200, 23-page PDF). Used as a second copy; quotes and page numbers were taken from the IRE reprint above. |
| https://www.mit.edu/~dxh/marvin/web.media.mit.edu/~minsky/papers/steps.html | Minsky’s HTML posting of the same paper (HTTP 200). Opened; not used for verbatim quotes (page numbers come from the IRE reprint). |
| https://web.stanford.edu/class/psych209/Readings/SuttonBartoIPRLBook2ndEd.pdf | Course copy of a 2014–2015 “second edition, in progress” draft (352 pages). Opened and searched for terminology. The published 2018/2020 book from the Wayback snapshot was used for quotations and page numbers instead, because the draft pagination and some wording differ (the draft’s “basic mechanism for temporal credit assignment” sentence does not appear in that form at the start of Chapter 12 in the 2020 PDF). |

## Failed or discarded

| URL | Result |
|-----|--------|
| http://incompleteideas.net/book/the-book.html and http://incompleteideas.net/book/RLbook2020.pdf (and www / https variants, plus `bookdraft2017nov5.pdf`) | Live author site returned HTTP 500 this run (HTTPS also had a certificate problem). The Internet Archive copy of `RLbook2020.pdf` listed above was opened instead; the citation records both the canonical author URL and the snapshot actually used. |
| Sutton, R. S. (1984). *Temporal Credit Assignment in Reinforcement Learning*. Ph.D. thesis, University of Massachusetts, Amherst. | Not opened. The title and bibliographic details are taken only as they appear in the 2020 book’s reference list. No quotation is taken from the thesis. |
| Stack Exchange HTML via curl from the box IP; earlier API calls from the box IP | API throttle / Cloudflare-style blocks on the box. Worked around only by using the official API and the public page through a different fetch path, as the brief instructs. |

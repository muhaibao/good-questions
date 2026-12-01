# Sources opened for 2026-12-02-ai-lottery

## Quoted (verbatim excerpts used in the answer)

| URL | What was opened | Quoted? |
|-----|-----------------|---------|
| https://arxiv.org/pdf/1803.03635 (also https://arxiv.org/abs/1803.03635) | Jonathan Frankle and Michael Carbin, “The Lottery Ticket Hypothesis: Finding Sparse, Trainable Neural Networks,” ICLR 2019 camera ready, arXiv:1803.03635v5, 4 March 2019, 42 pages, HTTP 200, `application/pdf`. PDF banner: “Published as a conference paper at ICLR 2019.” Affiliations on the title page: both authors, MIT CSAIL (jfrankle@csail.mit.edu, mcarbin@csail.mit.edu). Abstract page comments: “ICLR camera ready.” Extracted with `pdftotext`; page numbers are those printed in this PDF. | Yes: the official statement of the hypothesis, p. 2 (Introduction); the “won the initialization lottery” sentence from the abstract, p. 1. |
| https://arxiv.org/pdf/1912.05671 (also https://arxiv.org/abs/1912.05671) | Jonathan Frankle, Gintare Karolina Dziugaite, Daniel M. Roy, and Michael Carbin, “Linear Mode Connectivity and the Lottery Ticket Hypothesis,” arXiv:1912.05671v4, 18 July 2020, 30 pages, HTTP 200. Footnotes on p. 1: MIT CSAIL (Frankle, Carbin); Element AI (Dziugaite); University of Toronto and Vector Institute (Roy). Proceedings line: *Proceedings of the 37th International Conference on Machine Learning*, Vienna, Austria, PMLR 119, 2020. Extracted with `pdftotext`. Quote locators use this v4 PDF’s page numbers. | Yes: the abstract sentence on stability at initialization vs early in training (p. 1); the matching-stability sentence in §6 Conclusions (p. 9); the sentence that “winning ticket” is no longer appropriate when rewinding to k > 0 (§4.1, p. 5). |

## Opened, used for paraphrase or metadata, not quoted

| URL | Notes |
|-----|--------|
| https://proceedings.mlr.press/v119/frankle20a.html | HTTP 200 official ICML / PMLR record. Bibliographic data used: *Proceedings of the 37th International Conference on Machine Learning*, PMLR 119:3259–3269, 2020. The abstract text on this page matches the quoted abstract sentence; page numbers in the draft follow the arXiv v4 PDF, not the 3259–3269 pagination. |
| https://proceedings.mlr.press/v119/frankle20a/frankle20a.pdf | HTTP 200 official 11-page PMLR PDF. Opened to confirm that a proceedings copy exists and is valid. Quotes were taken from the longer arXiv v4 PDF (which includes material paginated beyond the 11-page main proceedings file). The `http://` (non-TLS) copy of the same PDF returned HTTP 500 and was not used. |

## Failed or discarded

| URL | Result |
|-----|--------|
| https://openreview.net/forum?id=rJl-b3RcF7 | Request was redirected to an OpenReview “challenge” interstitial (`/challenge?redirect=...`). The forum HTML was not recovered. |
| https://openreview.net/pdf?id=rJl-b3RcF7 | HTTP 403. |
| https://api.openreview.net/notes?forum=rJl-b3RcF7 | HTTP 403 JSON. ICLR camera-ready status is therefore taken from the arXiv v5 PDF banner and abstract-page comments, not from OpenReview metadata. |
| Liu et al. (2019) and Gale et al. (2019), cited inside the 2020 paper as earlier reports that IMP fails at larger scale | Not opened. Mentions in the draft are attributed as reports inside the opened ICML paper. |
| arXiv:1903.01611 (“Stabilizing the Lottery Ticket Hypothesis”) | Abstract page was HEAD-checked (HTTP 200) as a possible earlier version of the same research line; the full PDF was not used, because the published ICML / arXiv:1912.05671v4 text was opened instead. |

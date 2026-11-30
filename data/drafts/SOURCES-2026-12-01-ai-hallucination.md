# Sources opened for 2026-12-01-ai-hallucination

## Quoted (verbatim excerpts used in the answer)

| URL | What was opened | Quoted? |
|-----|-----------------|---------|
| https://arxiv.org/pdf/2202.03629 (also https://arxiv.org/abs/2202.03629) | Ziwei Ji et al., “Survey of Hallucination in Natural Language Generation,” arXiv:2202.03629v7, 14 July 2024, 59 pages, HTTP 200, `application/pdf`. Author block: Center for Artificial Intelligence Research (CAiRE), Hong Kong University of Science and Technology, Clear Water Bay, Hong Kong. Footnote: §13 “was updated in Jan 2024.” Extracted with `pdftotext`; page numbers are those printed in this v7 PDF. | Yes: the “most inclusive and standard” definition on p. 4; the caveat that extrinsic hallucination is not always erroneous, p. 4; the source–reference divergence sentence on p. 5; the Parikh et al. / training-and-modeling sentence on p. 8. |
| https://arxiv.org/pdf/2509.04664 (also https://arxiv.org/abs/2509.04664) | Adam Tauman Kalai, Ofir Nachum, Santosh S. Vempala, and Edwin Zhang, “Why Language Models Hallucinate,” arXiv:2509.04664v1, 4 September 2025, 36 pages, HTTP 200. Affiliations printed on p. 1: OpenAI, OpenAI, Georgia Tech, OpenAI. Extracted with `pdftotext`. Treated as an arXiv preprint (also posted by OpenAI), not as a peer-reviewed article. | Yes: the abstract’s “reward guessing” / “errors in binary classification” passage, p. 1; “Put simply, most evaluations are not aligned,” p. 4; “existing primary evaluations overwhelmingly penalize uncertainty,” p. 4. |

## Opened, used for paraphrase or metadata, not quoted

| URL | Notes |
|-----|--------|
| https://api.crossref.org/works/10.1145/3571730 | HTTP 200 JSON. Used only for the published *ACM Computing Surveys* record: vol. 55, no. 12, pp. 1–38, published online 2023-03-03, DOI 10.1145/3571730, and the journal author list (which does not include the three authors added on arXiv v7). No quotation. |
| https://researchportal.hkust.edu.hk/en/publications/survey-of-hallucination-in-natural-language-generation/ | HTTP 200 institutional record page. Used only as a second check that the survey exists as an HKUST publication; no quotation. |
| https://cdn.openai.com/pdf/d04913be-3f6f-4d2b-b283-ff432ef4aaa5/why-language-models-hallucinate.pdf | HTTP 200, 36-page PDF dated 2025-09-03, same work as the arXiv v1 PDF. Opened as a second legal copy; quotes and page numbers were taken from the arXiv PDF. |
| https://openai.com/index/why-language-models-hallucinate/ | HTTP 200 HTML announcement page. Opened; not quoted. |
| https://arxiv.org/abs/2202.03621 and its PDF | Opened because the brief listed this ID. It is a different paper (Baykal et al., “Bandit Sampling for Multiplex Networks,” 8 pages). Not used. The survey is 2202.03629. |

## Failed or discarded

| URL | Result |
|-----|--------|
| https://dl.acm.org/doi/10.1145/3571730 and `/doi/full/10.1145/3571730` | HTTP 403 from this environment. Journal pagination and the 2023 CSUR PDF were therefore not opened; v7 arXiv pagination is used for quotes. |
| Maynez et al. (2020) and other items cited inside Ji or Kalai (Parikh et al., Dziri et al., Longpre et al., Falke et al. [66], Kalai & Vempala 2024, etc.) | Not opened. Mentions in the draft are attributed as reports inside the opened survey or preprint; the 25% summarization figure in Ji p. 9 is recorded only as a cited number we did not independently verify, and is not used as a main-text statistic. |

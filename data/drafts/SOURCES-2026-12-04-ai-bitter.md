# Sources opened for 2026-12-04-ai-bitter

## Quoted (verbatim excerpts used in the answer)

| URL | What was opened | Quoted? |
|-----|-----------------|---------|
| http://www.incompleteideas.net/IncIdeas/BitterLesson.html | Rich Sutton, “The Bitter Lesson,” dated March 13, 2019. Full essay text was opened with the WebFetch tool in this run (the page prints the title, the byline “Rich Sutton,” and the date). No institutional affiliation is printed on the page. | Yes: the opening sentence on general methods that leverage computation; the four-point statement of the historical observations; the closing sentence “We want AI agents that can discover like we can, not which contain what we have discovered.” |
| https://www.cs.utexas.edu/~eunsol/courses/data/bitter_lesson.pdf | HTTP 200, `application/pdf`, 2 pages, Last-Modified 4 February 2022. A printout of the same official page (footer: `www.incompleteideas.net/IncIdeas/BitterLesson.html`). Extracted with `pdftotext` and used to confirm that the quoted sentences match the official essay wording. | Used as a second legal copy to confirm quotations; no wording was taken from this file that is absent from the official essay. |
| https://arxiv.org/pdf/2002.06177 (also https://arxiv.org/abs/2002.06177) | Gary Marcus, “The Next Decade in AI: Four Steps Towards Robust Artificial Intelligence,” arXiv:2002.06177v3, 19 February 2020 (submitted 14 February 2020), HTTP 200. The PDF title page prints “Gary Marcus,” “Robust AI,” and “17 February 2020.” Extracted with `pdftotext`; printed page numbers in this PDF were used as locators. | Yes: the sentence limiting Sutton’s examples to closed-ended domains, p. 8; the two-sentence passage on applying sheer computational power to open-ended domains, p. 8. |

## Opened, used for paraphrase or metadata, not quoted

| URL | Notes |
|-----|--------|
| https://arxiv.org/abs/2002.06177 | HTTP 200. Abstract-page metadata (v3, comments “5 figures,” subjects cs.AI / cs.LG). No quotation. |
| https://archive.org/wayback/available?url=http://www.incompleteideas.net/IncIdeas/BitterLesson.html | HTTP 200 JSON. The availability API reported a closest snapshot at `http://web.archive.org/web/20261202214640/http://www.incompleteideas.net/IncIdeas/BitterLesson.html` with status 200. | The snapshot itself was not successfully downloaded from the box (curl TLS failure, exit 35). Not used for quotations. |
| https://arxiv.org/pdf/1911.01547 and https://arxiv.org/abs/1911.01547 | François Chollet, “On the Measure of Intelligence,” arXiv:1911.01547v2, HTTP 200. Opened while looking for a published discussion of priors versus scale. The paper does not discuss Sutton’s essay by name (the only Sutton citation found is Sutton & Barto’s textbook). Not used as a view or quotation, to avoid inventing a direct critique. |

## Failed or discarded

| URL | Result |
|-----|--------|
| http://www.incompleteideas.net/IncIdeas/BitterLesson.html via `curl` from the box | HTTP/1.1 500 from a Pingora proxy (empty body). HTTPS to `www.incompleteideas.net` failed TLS verification (self-signed certificate). The official URL is still used as `source_url` because the same page was successfully opened with WebFetch in this run and confirmed against the course PDF printout. |
| https://web.archive.org/web/20261202214640/http://www.incompleteideas.net/IncIdeas/BitterLesson.html | `curl` from the box failed (TLS exit 35). Not used. |

# Sources opened for 2026-12-06-biz-ideas

## Quoted (verbatim excerpts used in the answer)

| URL | What was opened | Quoted? |
|-----|-----------------|---------|
| https://web.stanford.edu/~chadj/IdeaPF.pdf | Nicholas Bloom, Charles I. Jones, John Van Reenen, and Michael Webb, “Are Ideas Getting Harder to Find?,” *American Economic Review* 110(4) (April 2020): 1104–1144. DOI 10.1257/aer.20180338. HTTP 200 on HTTPS, `application/pdf`, 1,038,646 bytes, 41 pages, AER PDFplus typesetting. Author affiliations as printed on p. 1104. | Yes: abstract sentence “everywhere we look we find that ideas, and the exponential growth they imply, are getting harder to find,” p. 1104; conclusion paragraph on research productivity falling in half every 13 years, p. 1138. |
| https://www.oecd.org/content/dam/oecd/en/publications/reports/2023/06/artificial-intelligence-in-science_4f3d6efd/a8d820bd-en.pdf | OECD (2023), *Artificial Intelligence in Science: Challenges, Opportunities and the Future of Research*, OECD Publishing, Paris, https://doi.org/10.1787/a8d820bd-en. HTTP 200, official PDF, 300 pages, 5,278,612 bytes. Chapter used: Matt Clancy (byline “M. Clancy, Institute for Progress, United States”), “Are ideas getting harder to find? A short review of the evidence,” printed pp. 51–57. The volume states that essays in Parts I–IV are the responsibility of the named authors and should not be reported as representing the views of the OECD or its member countries. | Yes: conclusion questions on whether ideas are “literally” harder to find (proxies, not ideas), p. 56; paragraph on whether technology has stagnated since the 1970s (including the printed wording “technological process slows”), p. 56. |

## Opened, used for paraphrase or metadata, not quoted

| URL | Notes |
|-----|--------|
| https://www.aeaweb.org/articles?id=10.1257/aer.20180338 | HTTP 200 HTML journal page. Confirmed title, authors, *AER* 110(4) April 2020, pages 1104–44, and the published abstract. The page’s PDF-delivery URL (`/articles/pdf/doi/10.1257/aer.20180338`) returned HTML rather than a PDF, so the Stanford typeset file was used for quotations and page numbers. |
| https://researchonline.lse.ac.uk/id/eprint/104481/1/aer.20180338.pdf | HTTP 200, `application/pdf`, Content-Disposition `aer.20180338.pdf`, 1,183,066 bytes (LSE Research Online copy). Headers confirmed; file not used as the quotation base because the Stanford AER PDF already provided complete typeset text and printed pages. |

## Failed or discarded

| URL | Result |
|-----|--------|
| http://web.stanford.edu/~chadj/IdeaPF.pdf | HTTP 500 (Pingora) on the plain `http` URL listed in the assignment. The identical path over HTTPS opened and was used as `source_url`. |
| https://ageconsearch.umn.edu/record/320517/ (and `/files/P22-06.pdf`, `/bitstream/320517/2/P22-06.pdf`) | HTTP 202 with AWS WAF challenge (`x-amzn-waf-action: challenge`). Julian M. Alston and Philip G. Pardey, “Are Ideas Really Getting Harder to Find?” (University of Minnesota Department of Applied Economics Staff Paper P22-6, 2022) could not be opened and was not used as a source. |
| https://ideas.repec.org/p/ags/umaesp/320517.html | HTTP 200 HTML catalog record only; no full text opened. |
| https://www.oecd.org/en/publications/artificial-intelligence-in-science_a8d820bd-en/full-report/are-ideas-getting-harder-to-find-a-short-review-of-the-evidence_d04ed99b.html | HTTP 403, Cloudflare challenge. The same chapter was read from the official book PDF listed above. |
| Guzey and Rischel blog; Asterisk magazine essay; Cauwels and Sornette working paper | Mentioned or cited inside the opened Clancy chapter. Not opened independently in this run; no quotations or extra numbers were taken from them. |

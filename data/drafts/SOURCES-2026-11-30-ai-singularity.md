# Sources opened for 2026-11-30-ai-singularity

## Quoted (verbatim excerpts used in the answer)

| URL | What was opened | Quoted? |
|-----|-----------------|---------|
| https://languagelog.ldc.upenn.edu/myl/Good1964.pdf | I. J. Good, “Speculations Concerning the First Ultraintelligent Machine.” Elsevier chapter PDF whose metadata title is the official DOI `10.1016/S0065-2458(08)60418-0`. 58 pages, printed pagination 31–88. HTTP 200, `application/pdf`. Extracted with `pdftotext`; the title-page affiliation was checked against a rendered page image (Trinity College, Oxford, and Atlas Computer Laboratory, Chilton, Berkshire). Volume, editors and publisher were confirmed from the bibliography of Vinge 1993 (opened below), which cites *Advances in Computers*, vol. 6, Franz L. Alt and Morris Rubinoff eds., pp. 31–88, 1965, Academic Press. The DOI landing page itself returned no usable bibliographic text this run. | Yes: the definition of an ultraintelligent machine and the “intelligence explosion” / “last invention” paragraph on p. 33. The p. 78 forecast that such a machine would “more probable than not” be built “within the twentieth century” was paraphrased (and flagged as an unfulfilled dating claim), not separately quoted. |
| https://ntrs.nasa.gov/api/citations/19940022856/downloads/19940022856.pdf | Official NASA NTRS PDF of Vernor Vinge, “The Coming Technological Singularity: How to Survive in the Post-Human Era,” VISION-21 / NASA CP-10129, 1993. Opened via WebFetch (direct curl to NTRS hit TLS/HTML-landing problems). Affiliation on the paper: Department of Mathematical Sciences, San Diego State University. | Yes, cross-checked against the author’s own HTML copy (next row). Quotes were taken from the clearer HTML text after checking that the corresponding passages are in the NASA PDF. |
| https://edoras.sdsu.edu/~vinge/misc/singularity.html | Vinge’s own posted copy of the same 1993 article (verbatim copying permitted, notice preserved). HTTP/WebFetch successful. Used to take clean wording of the “I think it's fair to call this event a singularity…” sentence and the “before 2005 or after 2030” forecast, and to read reference [10] (the Good 1965 bibliographic entry). | Yes, the two quotations just named. |
| https://consc.net/papers/singularity.pdf | David J. Chalmers, “The Singularity: A Philosophical Analysis,” *Journal of Consciousness Studies* 17:7–65, 2010. Author-posted PDF, HTTP 200 from `https://consc.net/...` (the `http://` URL returned 500). 56 pages. Extracted with `pdftotext`. No institutional affiliation appears on the title page; identity is therefore given only as author of this article. | Yes: the opening definition of the singularity as an intelligence explosion (p. 1); “I do not think that there are knockdown arguments against any of these three sorts of obstacles…” (p. 19); the “Speaking for myself…” assessment (p. 22). |

## Opened, used for paraphrase or metadata, not quoted

| URL | Notes |
|-----|--------|
| https://api.stackexchange.com/2.3/questions/17?site=ai&filter=withbody and `.../questions/17/answers?site=ai&filter=withbody&sort=votes` | Official API confirmed the question URL, score, and the display name **WilliamKF**. Answers were opened for context only; forum answers are not used as scholarly authorities or quote sources. One API call from the box succeeded before the IP was throttled; later answer-list calls succeeded via WebFetch. |
| https://ai.stackexchange.com/questions/17/what-is-the-concept-of-the-technological-singularity | Public question page (WebFetch). Author name matches the API. |

## Failed or discarded

| URL | Result |
|-----|--------|
| http://incompleteideas.net/papers/Good65ultraintelligent.pdf | HTTP 500 this run (same host outage as the Sutton book). The Elsevier/Language Log PDF listed above was opened instead. |
| http://consc.net/papers/singularity.pdf | HTTP 500. The `https://consc.net/papers/singularity.pdf` copy was opened and is the URL cited. |
| https://ntrs.nasa.gov/archive/nasa/casi.ntrs.nasa.gov/19940022856.pdf | Returned an HTML landing page rather than a PDF to curl. The official `/api/citations/.../downloads/...pdf` path was opened via WebFetch. |
| https://doi.org/10.1016/S0065-2458(08)60418-0 | Fetch returned no usable bibliographic body this run. Volume/editor/publisher for Good 1965 are taken from Vinge’s opened bibliography, and pages 31–88 plus the DOI itself from the opened chapter PDF. |

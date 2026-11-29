# Sources opened for 2026-11-30-sci-bigbang-point

## Important correction to the assigned source_url

The brief gave `https://physics.stackexchange.com/questions/136160/did-the-big-bang-happen-at-a-point` and asked that the author be confirmed via the Stack Exchange API for question id **136160**, site=`physics`.

The official API (and a subsequent title search) shows that question **136160** is a different post: “Why is the Earth's moon so big?”, asked by **Bryson S.** The URL slug `/did-the-big-bang-happen-at-a-point` does not match that item.

The question that actually has the assigned title is **136860**:  
https://physics.stackexchange.com/questions/136860/did-the-big-bang-happen-at-a-point  
asked by **John Rennie** (display name confirmed via the API). The draft uses this correct URL and author, and records the 136160 mix-up here and in the consensus note.

## Quoted (verbatim excerpts used in the answer)

| URL | What was opened | Quoted? |
|-----|-----------------|---------|
| https://web.archive.org/web/20110514230541/http://map.gsfc.nasa.gov/universe/bb_concepts.html | Official NASA / WMAP page “WMAP Big Bang Concepts.” HTTP 200 archive snapshot (2011-05-14). The live URLs `https://map.gsfc.nasa.gov/universe/bb_concepts.html` and `https://wmap.gsfc.nasa.gov/universe/bb_concepts.html` now redirect to the current “WMAP Overview” page on science.nasa.gov and no longer carry these paragraphs; they were opened, but quotations come only from the 2011 concepts text. | Yes: “The Big Bang did not occur at a single point in space as an ‘explosion.’…” and the following distinction between the region inside our horizon and the whole of space, including the denial of a “center of expansion.” |
| https://www.astro.ucla.edu/~wright/nocenter.html | Edward L. Wright, Cosmology FAQ entry “Where was the center of the Big Bang?” Opened with WebFetch (initial curl from the box failed on TLS). Author identity taken from the FAQ index page’s copyright line, “© 1996–2013 Edward L. Wright,” and the link “Ned Wright’s Home Page.” | Yes: the opening two sentences, “The Big Bang has no center. It is not an explosion radiating from a point.” The velocity-diagram argument is paraphrased. |
| https://www.astro.ucla.edu/~wright/infpoint.html | Wright, Cosmology FAQ entry “How can the Universe be infinite if it was all concentrated into a point at the Big Bang?” Same fetch path as above. | Yes: “The Universe was not concentrated into a point at the time of the Big Bang. But the observable Universe was concentrated into a point.” |
| https://web.archive.org/web/20060527202701id_/http://www.mso.anu.edu.au/~charley/papers/LineweaverDavisSciAm.pdf | Charles H. Lineweaver & Tamara M. Davis, “Misconceptions about the Big Bang,” *Scientific American*, March 2005, pp. 36–45. 11-page PDF (InDesign source name `sad0305Line6p.indd`). Direct HTTPS/HTTP access to `www.mso.anu.edu.au/~charley/papers/LineweaverDavisSciAm.pdf` failed this run (TLS / HTTP 500); WebFetch of the live ANU URL also produced text, but page numbers were taken from the Archive PDF. Author bios (Mount Stromlo Observatory, near Canberra) are on the article’s “The Authors” block. Volume/issue numbers are **not** cited, because they do not appear in the opened PDF. | Yes: the “do not take the term ‘big bang’ too literally / not a bomb in the center…” bullet on p. 38; the figure caption “The space we inhabit is itself expanding. There was no center to this explosion; it happened everywhere.” on p. 39. The “grapefruit” / observable-universe clarification and “strictly speaking, the big bang model has very little to say about the big bang itself” were paraphrased from pp. 38–39. |

## Opened, used for paraphrase or metadata, not quoted

| URL | Notes |
|-----|--------|
| https://api.stackexchange.com/2.3/questions/136160?site=physics&filter=withbody and the matching answers endpoint | Used to discover that 136160 is the Moon-size question (author Bryson S.). |
| https://api.stackexchange.com/2.3/search/advanced?site=physics&title=Did%20the%20Big%20Bang%20happen%20at%20a%20point&filter=withbody | Located the correct item, question id **136860**, author **John Rennie**. |
| https://api.stackexchange.com/2.3/questions/136860/answers?site=physics&filter=withbody&sort=votes | Opened the answers (including John Rennie’s accepted answer) for context. Forum exposition of the FRW metric and of singularities was **not** used as a primary source or as a quotation; the scholarly claims are taken from the official/FAQ/magazine texts above. |
| https://physics.stackexchange.com/questions/136860/did-the-big-bang-happen-at-a-point | Public URL of the correct question (used as `source_url`). |
| https://www.astro.ucla.edu/~wright/cosmology_faq.html | FAQ index. Used to confirm the site title and the copyright / “Ned Wright’s Home Page” line. |
| https://imagine.gsfc.nasa.gov/ask_astro/cosmology.html | NASA GSFC “Imagine the Universe! / Ask an Astrophysicist” cosmology FAQ (HTTP 200). Contains a congruent statement by J. K. Cannizzo that the Big Bang “occurred everywhere all at once” and “You could not assign a location to it,” and a Padi Boyd answer that we are not at the center of the Universe. Opened and checked; not quoted, because the WMAP, Wright and Lineweaver–Davis passages already cover the same ground with clearer locators. |
| https://science.nasa.gov/mission/webb/big-bang-q-and-a/ | Opened (HTTP 200). Not used for claims or quotations in the draft. |

## Failed or discarded

| URL | Result |
|-----|--------|
| https://www.mso.anu.edu.au/~charley/papers/LineweaverDavisSciAm.pdf and `http://www.mso.anu.edu.au/~charley/papers/LineweaverDavisSciAm.pdf` | Direct curl: TLS errors or HTTP 500. The 2006 Internet Archive PDF listed above was opened instead; the citation records both the canonical ANU URL and the snapshot used. |
| Author-posted draft of Barbara Ryden, *Introduction to Cosmology* | No clearly legal author-posted draft was found this run. Third-party copies of the published book were not used. |
| Hawking–Penrose singularity-theorem papers, Weinberg or Hawking popular/textbook excerpts | Not opened. The draft distinguishes a “point in space” from a spacetime singularity only in general terms, and says so in `open_parts`. |
| ESA Planck public pages; other NASA “Universe 101” pages beyond those listed | Not relied on. The WMAP 2011 concepts page already supplied an official NASA statement. |

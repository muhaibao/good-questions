# Sources opened for 2026-12-04-sci-baryon

## Quoted (verbatim excerpts used in the answer)

| URL | What was opened | Quoted? |
|-----|-----------------|---------|
| https://iopscience.iop.org/article/10.1088/1367-2630/14/9/095012/pdf (article page https://iopscience.iop.org/article/10.1088/1367-2630/14/9/095012 also HTTP 200) | Laurent Canetti, Marco Drewes, and Mikhail Shaposhnikov, “Matter and antimatter in the universe,” *New Journal of Physics* 14 (2012) 095012, official open-access PDF, HTTP 200, `application/pdf`, 20 pages of article text plus a cover sheet (21 PDF pages). Received 12 April 2012, published 17 September 2012, CC BY-NC-SA 3.0. Affiliations: Canetti and Shaposhnikov — ITP, EPFL, Lausanne; Drewes (corresponding author, marco.drewes@tum.de) — Institut für Theoretische Teilchenphysik und Kosmologie, RWTH Aachen, and Physik Department T31, Technische Universität München. Extracted with `pdftotext`; locators use the journal page numbers printed at the top of each page (pp. 1–20). | Yes: the Introduction sentence on almost complete annihilation in the cooling plasma, p. 2; the two sentences on η ∼ 10^{-10} as a tiny number in the past, p. 3; the statement of the three Sakharov conditions as reported in the review (including the footnote mark “6” after “[10]”), p. 3; the sentence that CP violation and the deviation from equilibrium during electroweak symmetry breaking are both too small, p. 4; the two concluding sentences that the asymmetry cannot be explained within the SM and is one of the few observational proofs of physics beyond the SM, p. 16. |
| https://home.cern/science/physics/antimatter | CERN official page “Antimatter,” HTTP 200, HTML, Last-Modified 3 December 2026 12:31:09 GMT (server header). Opened with both `curl` and WebFetch in this run. | Yes: the two sentences “However, what we observe is neither of the above. The Universe is clearly not empty, yet the 50% of antimatter is nowhere to be found.” from the section “The matter-antimatter asymmetry problem.” |

## Opened, used for paraphrase or metadata, not quoted

| URL | Notes |
|-----|--------|
| https://arxiv.org/pdf/1204.4186 and https://arxiv.org/abs/1204.4186 | HTTP 200. arXiv:1204.4186v2, 5 November 2012 (submitted 18 April 2012), 20 pages, report number TTK-12-04. Abstract page states that this version is identical to the published article up to a few updates in the references, and gives the journal reference New J. Phys. 14 (2012) 095012 and DOI 10.1088/1367-2630/14/9/095012. Used to locate the official NJP copy and to cross-check argument structure. Quotations and page numbers follow the official NJP PDF, whose section numbering is Arabic and whose bibliography numbering differs slightly from the arXiv preprint. |
| https://web.archive.org/web/20260101160139/https://home.cern/science/physics/matter-antimatter-asymmetry-problem | Opened with WebFetch (Wayback snapshot dated 1 January 2026). An older CERN explainer of the same observational puzzle. Used only as a cross-check; not cited as a reference, because the live official “Antimatter” page already covers the same qualitative claim. The draft states that this archive was opened. |
| https://inspirehep.net/api/literature/51345 | HTTP 200 JSON. Bibliographic record for Sakharov 1967 (Pisma Zh. Eksp. Teor. Fiz. 5 (1967) 32 / JETP Lett. 5 (1967) 24, and 1991 Usp. reprints). Used only to locate possible legal copies. No document PDF was attached in the record in a form that this run successfully downloaded. |

## Failed or discarded

| URL | Result |
|-----|--------|
| https://home.cern/science/physics/matter-antimatter-asymmetry-problem | Live URL confirmed HTTP 404 in this run. Not used as `source_url` or as a reference URL. |
| http://jetpletters.ru/ps/1643/article_25089.shtml and related JETP Letters PDF URLs (`jetpletters.ru` / `jetpletters.ac.ru`) | `curl` from the box returned HTTP 500 (Pingora, empty body). WebFetch of the official article landing page succeeded and confirmed the 1967 record (“Violation of CP Invariance, C Asymmetry, and Baryon Asymmetry of the Universe,” vol. 5, issue 1, p. 24) and a “Download PDF file” link, but the PDF itself was not successfully retrieved as a readable full text in this run. Sakharov is therefore discussed only as reported in Canetti et al. 2012; no sentence is quoted from Sakharov. |
| https://iopscience.iop.org/article/10.1070/PU1991v034n05ABEH002497 and …/pdf | HTTP 200 but `content-type: text/html` (guest / abstract or download interstitial), not a usable full-text PDF of the 1991 *Sov. Phys.—Usp.* reprint. Not quoted. |

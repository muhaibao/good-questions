# Sources opened for 2026-12-07-ai-descent

## Quoted (verbatim excerpts used in the answer)

| URL | What was opened | Quoted? |
|-----|-----------------|---------|
| https://www.cs.columbia.edu/~djhsu/papers/biasvariance-pnas.pdf | Mikhail Belkin, Daniel Hsu, Siyuan Ma, and Soumik Mandal, “Reconciling modern machine-learning practice and the classical bias–variance trade-off,” *PNAS*. Author-hosted typographic PNAS PDF, 6 pages, footers “PNAS Latest Articles \| N of 6”. Affiliations as on the title page. HTTP 200. | Yes: abstract sentence defining the “double-descent” curve (PDF “1 of 6”); early-stopping paragraph that the interpolation peak is hard to observe (PDF “5 of 6”). |
| https://iopscience.iop.org/article/10.1088/1742-5468/ac3a74/pdf | Preetum Nakkiran, Gal Kaplun, Yamini Bansal, Tristan Yang, Boaz Barak, and Ilya Sutskever, “Deep double descent: where bigger models and more data hurt,” *J. Stat. Mech.* (2021) 124003. Official IOP PDF, 33 pages including a cover sheet; typographic page numbers are in the footer (cover = PDF p. 1, so typographic p. N = PDF p. N+1). Received 26 Oct 2021, accepted 9 Nov 2021, published 29 Dec 2021. Affiliations: Harvard University and OpenAI. HTTP 200. | Yes: full Abstract (typographic p. 1 / PDF p. 2); early-stopping caveat that more data hurting has not been observed under optimal early-stopping (typographic p. 15 / PDF p. 16). |

## Opened, used for paraphrase / metadata, not quoted

| URL | Notes |
|-----|--------|
| https://pmc.ncbi.nlm.nih.gov/articles/PMC6689936/ | PMC full-article landing page for Belkin et al. HTTP 200. Used to confirm journal pagination *PNAS* 116(32): 15849–15854, issue date 6 Aug 2019, PMCID PMC6689936, PMID 31341078, editor, and the same affiliations as the Columbia PDF. Significance / Abstract text was visible and consistent with the Columbia PDF; quotations were taken from the typographic PDF, not from the HTML. The PMC PDF link returned only a “Preparing to download” proof-of-work interstitial, so no typographic PDF with 15849-series page numbers was obtained. |
| https://www.pnas.org/doi/10.1073/pnas.1903070116 | Official PNAS HTML. HTTP 403. Not used for quotations or page locators. |
| https://arxiv.org/pdf/1912.02292 and https://arxiv.org/abs/1912.02292 | arXiv:1912.02292v1 (4 Dec 2019), 24 pages, HTTP 200. Same author list; Nakkiran, Kaplun, Bansal, Yang, and Barak at Harvard University, Sutskever at OpenAI. Used only as a cross-check. The abs page shows a single version (v1) and no journal-reference block. Quotations and locators are from the 2021 *J. Stat. Mech.* official PDF, which the journal PDF itself describes as an updated version of the 2020 ICLR paper. |
| https://iopscience.iop.org/article/10.1088/1742-5468/ac3a74 | IOP HTML landing page for the same article, HTTP 200. Used only to confirm the official PDF accompanied a live article page. |
| https://api.crossref.org/works?query.bibliographic=Deep%20Double%20Descent%20Nakkiran&rows=5 | Crossref: journal article in *Journal of Statistical Mechanics: Theory and Experiment* 2021(12): 124003, DOI 10.1088/1742-5468/ac3a74. |
| https://openreview.net/forum?id=B1g5sA4twr and https://openreview.net/pdf?id=B1g5sA4twr | OpenReview redirected to a challenge/login page or returned 403. ICLR proceedings PDF not obtained. The journal PDF’s own footnote was used for the “updated version of ICLR 2020” statement. |

## Failed or discarded

| URL | Result |
|-----|--------|
| https://europepmc.org/articles/PMC6689936?pdf=render and Europe PMC ptpmcrender for PMC6689936 | HTTP 403. |
| https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6689936/pdf/pnas.201903070.pdf (and the pmc.ncbi.nlm.nih.gov equivalent) | HTTP 200 but HTML interstitial (“Preparing to download”), not a PDF. |
| A guessed ICLR 2020 proceedings PDF URL and a guessed JSTAT DOI with the wrong suffix | HTTP 404. Superseded by the correct IOP official PDF above. |

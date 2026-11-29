# SOURCES — 2026-11-22-psych-dreams

## Source question
- https://psychology.stackexchange.com/questions/643/what-is-the-current-accepted-science-behind-dream-interpretation
  - Opened this run (WebFetch). Question by Rahul (2012) asking which approach to dream interpretation is considered most “correct” by the scientific community.
  - Quoted? No.
  - Note: a later `curl -I` returned HTTP 403; the earlier fetch had already succeeded.

## Opened and cited
- https://psychclassics.yorku.ca/Freud/Dreams/
  - HTTP 200, plus chapter files dreams2.htm, dreams3.htm, dreams6*.htm, dreams7a.htm, dreams7b.htm (all HTTP 200). A. A. Brill 1913 translation of Freud, *The Interpretation of Dreams* (not the Strachey Standard Edition). Quotes from ch. 2 (popular methods), ch. 3 (wish-fulfilment), and ch. 7 (via regia).
  - Quoted? Yes.
- Hobson & McCarley 1977, *American Journal of Psychiatry* 134(12), 1335–1348.
  - Full PDF opened this run and checked against rendered page images (title page 1335; “Summary and Conclusions” on p. 1347). Quotes taken from p. 1347.
  - The PubMed record https://pubmed.ncbi.nlm.nih.gov/21570/ (HTTP 200) is listed as the stable URL; it is an abstract page, not the full text. The DOI https://doi.org/10.1176/ajp.134.12.1335 returned HTTP 403 this run.
  - Quoted? Yes.
- https://dreams.ucsc.edu/Library/domhoff_2019.pdf
  - HTTP 200. Domhoff, *Dreaming* 29(4) (2019), 265–302, author-posted PDF. Quotes from the Freudian-theory section and the Conclusion (p. 290).
  - Quoted? Yes.
- https://web.archive.org/web/2020/http://behavioralhealth2000.com/wp-content/uploads/2017/04/The-reinterpretation-of-dreams-An-evolutionary-hypothesis-of-the-function-of-dreaming.pdf
  - HTTP 200 (Wayback). Revonsuo, *Behavioral and Brain Sciences* 23 (2000), starting at p. 877. Quote from the abstract (p. 877).
  - Quoted? Yes.
  - The live URL http://behavioralhealth2000.com/wp-content/uploads/2017/04/The-reinterpretation-of-dreams-An-evolutionary-hypothesis-of-the-function-of-dreaming.pdf returned HTTP 500 this run. `https://doi.org/10.1017/s0140525x00004015` resolved (HTTP 200) but the opened full text was the Wayback PDF.
- https://pmc.ncbi.nlm.nih.gov/articles/PMC2814941/
  - HTTP 200. Nir & Tononi, *Trends in Cognitive Sciences* 14(2) (2010), 88–100, PMC full text. Quote from the “Contemporary dream research” section. Author PDF at yuvalnirlab.com first returned an interstitial/challenge page and was not used.
  - Quoted? Yes.

## Opened but used only as backups / not quoted
- https://archive.org/download/interpretationof1913freu/interpretationof1913freu_djvu.txt — HTTP 200, 1913 Brill scan OCR (noisy). Used to confirm the edition; quotes were taken from the cleaner York University HTML.
- https://archive.org/details/interpretationof1913freu — HTTP 200, landing page.
- Project Gutenberg (https://www.gutenberg.org/files/66048/66048-h/66048-h.htm and the corresponding .txt) — HTTP 503 this run. Not used.

## Failed
- Original Revonsuo host (behavioralhealth2000.com) — HTTP 500; Wayback copy used.
- Gutenberg Freud mirrors — HTTP 503.
- Hobson 1977 official DOI — HTTP 403; full text was opened from a downloaded journal PDF.
- Nir lab PDF — interstitial, not a usable full text.

# SOURCES — 2026-11-22-psych-golden

## Source question
- https://psychology.stackexchange.com/questions/1627/is-golden-ratios-association-with-perceived-beauty-a-myth
  - Opened this run (WebFetch). Question by user13107 (2012) on whether the golden ratio’s aesthetic appeal is scientifically supported.
  - Quoted? No.
  - Note: a later `curl -I` returned HTTP 403; the earlier fetch had already succeeded.

## Opened and cited
- https://davidsenouf.com/wp-content/uploads/2012/01/Misconceptions-about-the-Golden-Ratio-George-Markowsky.pdf
  - HTTP 200. Markowsky, *The College Mathematics Journal* 23(1) (1992), pp. 2–19 (JSTOR scan). Image-only text layer; OCR’d and key pages checked against rendered images (Φ glyph, p. 6 quote, p. 14 closing sentence).
  - Quoted? Yes.
- https://www.yorku.ca/christo/papers/Green.golden.Perception-1995.pdf
  - HTTP 200. Green, *Perception* 24 (1995), pp. 937–968 (author PDF). Quotes from abstract (p. 937) and assessment (p. 966); Fechner percentages taken from Green’s account of Fechner 1876 (p. 943), not from Fechner’s original book.
  - Quoted? Yes.
  - Note: `http://www.yorku.ca/christo/papers/Green.golden.Perception-1995.pdf` returned HTTP 500; the https URL worked.
- https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2814183/
  - HTTP 200. Pallett, Link & Lee, *Vision Research* 50(2) (2010), 149–154, author manuscript on PMC. Quotes from introduction and General Discussion.
  - Quoted? Yes.
  - The NIHMS PDF direct link first returned an interstitial HTML page; the PMC HTML full text was used instead. `https://doi.org/10.1016/j.visres.2009.11.003` resolved (HTTP 200) but was not the opened full text.
- https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0001201
  - HTTP 200. Di Dio, Macaluso & Rizzolatti, *PLoS ONE* 2(11) (2007), e1201. Full PDF also downloaded from the journal’s printable-PDF link. Quotes from abstract/conclusion (article p. 7); sample size and 76%/63% behavioral figures taken from the paper.
  - Quoted? Yes.

## Opened only in abstract/secondary form, or not used
- McManus 1980, Russell 2000, Boselie, Höge, and McManus et al. 2010 were mentioned in the SE thread or in Green’s review. Full texts were not successfully opened this run, so they are not cited or quoted.
- No “Da Vinci used the golden ratio” claim was quoted from secondary retellings; Markowsky’s critique of those claims was used instead.

## Failed
- http://aturing.umcs.maine.edu/~markov/GoldenRatio.pdf — HTTP 500.
- https://doi.org/10.1068/p240937 and https://doi.org/10.1080/07468342.1992.11973428 — HEAD 403 this run; author/scan PDFs above were used instead.

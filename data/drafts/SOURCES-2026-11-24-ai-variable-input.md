# Sources opened for 2026-11-24-ai-variable-input

## Quoted (verbatim excerpts used in the answer)

| URL | What was opened | Quoted? |
|-----|-----------------|---------|
| https://papers.baulab.info/papers/Elman-1990.pdf | Public copy of Jeffrey L. Elman, “Finding Structure in Time,” *Cognitive Science* 14 (1990), 179–211. HTTP 200, 33 pages. Correspondence address on p. 179: Center for Research in Language, C-008, University of California, La Jolla, CA 92093. A second copy at https://jontallen.ece.illinois.edu/Public/Elman-FindingStructureinTime.90.pdf was also downloaded (HTTP 200) as a check. | Yes: the paragraph on p. 181 about the shift register imposing a rigid limit on duration and suggesting equal-length vectors, especially troublesome for language and variable-length patterns. |
| https://arxiv.org/pdf/1409.3215 | arXiv:1409.3215v3 (14 Dec 2014), Ilya Sutskever, Oriol Vinyals, Quoc V. Le, all listed as Google. Valid 9-page PDF, HTTP 200. | Yes: the abstract sentence on mapping an input sequence to a fixed-dimensional vector with one LSTM and decoding with another; and the introduction sentences on p. 1 about DNNs requiring fixed-dimensional encodings. |
| https://arxiv.org/pdf/1411.4038 | arXiv:1411.4038v2 (8 Mar 2015), Jonathan Long, Evan Shelhamer, Trevor Darrell, UC Berkeley. Valid 10-page PDF, HTTP 200. | Yes: the abstract sentence on fully convolutional networks that take input of arbitrary size and produce correspondingly-sized output (p. 1). |
| https://arxiv.org/pdf/1703.06114 | arXiv:1703.06114v3 (14 Apr 2018), Zaheer et al.; affiliations Carnegie Mellon University, with Zaheer and Smola also Amazon Web Services. Banner: 31st Conference on Neural Information Processing Systems (NIPS 2017). Valid PDF, HTTP 200, 29 pages. | Yes: the abstract contrast with fixed-dimensional vectors, and Property 1 on p. 2. Theorem 2 (countable-universe decomposition; fixed-size caveat for uncountable X) was paraphrased from p. 2, not block-quoted, because `pdftotext` broke the summation display. |

## Opened, used for paraphrase or metadata, not quoted

| URL | Notes |
|-----|--------|
| https://ai.stackexchange.com/questions/2008/how-can-neural-networks-deal-with-varying-input-sizes | Canonical question URL (used as `source_url`). Simple curl/urllib returned HTTP 403. Identity confirmed via https://api.stackexchange.com/2.3/questions/2008?site=ai&filter=withbody (HTTP 200): `display_name` Asciiom; title matches; asked 2016-09-23. WebFetch of the HTML also succeeded and was used only to confirm the prompt (fixed input layer vs variable text/images). Scholarly claims rest on the papers, not on the Stack Exchange answers. |
| https://ml.jku.at/publications/older/2604.pdf | Official institute copy of Hochreiter & Schmidhuber, “Long Short-Term Memory,” *Neural Computation* 9(8):1735–1780, 1997. HTTP 200, 32 pages, 396,938 bytes. Affiliations on the title page: Fakultät für Informatik, Technische Universität München; IDSIA, Lugano. Used for paraphrase of the recurrent-sequence setting and long-lag claims; not block-quoted. The older URL https://www.bioinf.jku.at/publications/older/2604.pdf failed to connect or returned 500. |
| https://arxiv.org/pdf/1706.03762 | arXiv:1706.03762v7 (2 Aug 2023), Vaswani et al. Valid 15-page PDF, HTTP 200. Affiliations: Google Brain / Google Research; Aidan N. Gomez, University of Toronto. Used to paraphrase that attention operates over positions in a sequence and that the paper’s “masking” (pp. 3, 5) is for the decoder’s auto-regressive property (setting illegal softmax inputs to −∞), not a documented padding-mask method. Not block-quoted. |
| https://jeffelman.ucsd.edu/research/publications/ | Elman’s publications page (HTTP 200). Lists the official PDF as http://crl.ucsd.edu/~elman/Papers/fsit.pdf (Adobe PDF version of the 1990 paper). Used only to identify the author-preferred URL. |

## Failed or discarded

| URL | Result |
|-----|--------|
| http://crl.ucsd.edu/~elman/Papers/fsit.pdf and https://crl.ucsd.edu/~elman/Papers/fsit.pdf | Official author URL listed on Elman’s publications page. HTTP 500 (http) or 404 (https, including `%7E` encoding) in this run. Public copies above were opened instead; the citation records both. |
| https://www.deeplearningbook.org/contents/convnets.pdf | Official Deep Learning book Chapter 9 PDF URL, HTTP 404. The HTML sibling https://www.deeplearningbook.org/contents/convnets.html returned 200 (pdf2htmlEX, 8.6 MB) but was not used for verbatim quotations or page locators. The draft says so and relies on Long et al. for the convolutional variable-size claim. |
| https://onlinelibrary.wiley.com/doi/pdf/10.1207/s15516709cog1402_1 | Wiley PDF of Elman 1990: Cloudflare / “Just a moment” challenge (HTTP 403). |
| https://direct.mit.edu/neco/article-pdf/9/8/1735/813796/neco.1997.9.8.1735.pdf | MIT Press LSTM PDF: HTTP 403. The JKU institute copy was used instead. |
| Recursive-network papers mentioned in the originating Stack Exchange thread | Not opened. The draft’s `open_parts` says so and does not describe their architecture. |

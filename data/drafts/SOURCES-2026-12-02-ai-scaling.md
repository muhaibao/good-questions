# Sources opened for 2026-12-02-ai-scaling

## Quoted (verbatim excerpts used in the answer)

| URL | What was opened | Quoted? |
|-----|-----------------|---------|
| https://arxiv.org/pdf/2001.08361 (also https://arxiv.org/abs/2001.08361) | Jared Kaplan, Sam McCandlish, Tom Henighan, Tom B. Brown, Benjamin Chess, Rewon Child, Scott Gray, Alec Radford, Jeffrey Wu, and Dario Amodei, “Scaling Laws for Neural Language Models,” arXiv:2001.08361v1, 23 January 2020, 30 pages, HTTP 200, `application/pdf`. Title-page affiliations: Kaplan — Johns Hopkins University and OpenAI; all other listed authors — OpenAI; Kaplan and McCandlish marked equal contribution. Extracted with `pdftotext`; page numbers are those printed in this PDF. | Yes: the “Smooth power laws” / “must flatten out eventually” paragraph, p. 3, §1.1; the “statistical mechanics” / “thermodynamics” sentence, p. 19, §8 Discussion. |
| https://arxiv.org/pdf/2203.15556 (also https://arxiv.org/abs/2203.15556) | Jordan Hoffmann, Sebastian Borgeaud, Arthur Mensch, Elena Buchatskaya, et al., “Training Compute-Optimal Large Language Models,” arXiv:2203.15556, submitted 29 March 2022. The opened PDF bears the v1 arXiv header (29 March 2022) and a copyright line “© 2023 DeepMind”; 36 pages, HTTP 200. Corresponding authors’ addresses use the deepmind.com domain; Hoffmann, Borgeaud, Mensch, and Sifre marked equal contributions. Extracted with `pdftotext`. Treated as an arXiv / DeepMind technical paper; no journal or conference pagination was found on the abstract page or PDF, so it is not cited as a NeurIPS (or other) proceedings article. | Yes: the abstract sentence on scaling model size and tokens equally (p. 1); the contrast sentence “should be scaled in equal proportions” in the introduction (p. 1). |
| https://arxiv.org/pdf/2305.16264 (also https://arxiv.org/abs/2305.16264) | Niklas Muennighoff, Alexander M. Rush, Boaz Barak, Teven Le Scao, Aleksandra Piktus, Nouamane Tazi, Sampo Pyysalo, Thomas Wolf, and Colin Raffel, “Scaling Data-Constrained Language Models,” arXiv:2305.16264v5, 28 June 2025, 50 pages (9-page main text in the comments), HTTP 200. Homepage affiliations printed on p. 1: Hugging Face; Harvard University (Barak); University of Turku (Pyysalo). Footer: “37th Conference on Neural Information Processing Systems (NeurIPS 2023).” Extracted with `pdftotext`. | Yes: the abstract sentences on up to 4 epochs of repeated data and the decay of added compute, p. 1. The same abstract wording appears in the official NeurIPS PDF opened below. |

## Opened, used for paraphrase or metadata, not quoted

| URL | Notes |
|-----|--------|
| https://papers.nips.cc/paper_files/paper/2023/hash/9d89448b63ce1e2e8dc7af72c984c196-Abstract-Conference.html | HTTP 200. Official NeurIPS 2023 abstract page. Bibliographic record: *Advances in Neural Information Processing Systems 36 (NeurIPS 2023)*, DOI 10.52202/075280-2191. Author line uses slightly shorter name forms (e.g. “Alexander Rush,” “Colin A Raffel”). No quotation. |
| https://papers.nips.cc/paper_files/paper/2023/file/9d89448b63ce1e2e8dc7af72c984c196-Paper-Conference.pdf | HTTP 200, official NeurIPS PDF, 19 numbered pages. Opened as a second legal copy of [3]; quotes and the arXiv v5 page numbers for the abstract were checked against this PDF (wording of the quoted abstract sentences matches). |
| https://papers.nips.cc/paper_files/paper/2023 | HTTP 200 listing page, used only to locate the official hash URL above. No quotation. |

## Failed or discarded

| URL | Result |
|-----|--------|
| Later papers on emergent abilities or “broken” scaling (e.g. Wei et al.; Schaeffer et al.) | Abstract pages were HEAD-checked as available, but the full texts were not opened for this draft. Emergence is mentioned only as an unopened question in `open_parts`, with no invented findings. |
| Journal or conference version of Hoffmann et al. (Chinchilla) | Not found on the arXiv abstract page (no journal-ref). Not cited as a peer-reviewed proceedings article. |

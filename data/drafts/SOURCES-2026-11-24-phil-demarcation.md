# Sources opened for 2026-11-24-phil-demarcation

## Quoted (verbatim excerpts used in the answer)

| URL | What was opened | Quoted? |
|-----|-----------------|---------|
| https://plato.stanford.edu/entries/pseudo-science/ | SEP “Science and Pseudo-Science,” author Sven Ove Hansson; first published 3 Sep 2008, substantive revision 28 Jul 2025. Full HTML, HTTP 200. | Yes: the more precise falsifiability formula in §4.3 (Hansson quoting Popper 1962, 39 — the 1962 book itself was not opened); and the “almost complete disagreement on the general criteria” sentence in §8. |
| https://plato.stanford.edu/entries/religion-science/ | SEP “Religion and Science,” author Helen De Cruz; first published 17 Jan 2017, substantive revision 3 Sep 2022. Full HTML, HTTP 200. | Yes: the independence-model criticism (“if religion were barred from making any statement of fact… religions do seem to make empirical claims”) in §1.3. The entry’s Gould 2001: 739 quotation was not reused, because that 2001 text was not opened. |
| https://jbburnett.com/resources/gould_nonoverlapping.pdf | PDF reprint of Stephen Jay Gould, “Nonoverlapping magisteria,” *Natural History*, March 1997. HTTP 200. Byline on the last page: teaches biology, geology, and the history of science at Harvard University; also Frederick P. Rose Honorary Curator in Invertebrates at the American Museum of Natural History. Reprint pagination is 1–9; original journal pages were not printed on this copy. | Yes: the NOMA definition and “net of science / net of religion” paragraph (reprint p. 4). |
| https://web.archive.org/web/20170104061453/http://www.stephenjaygould.org/library/gould_noma.html | Internet Archive snapshot of the stephenjaygould.org library reprint of the same essay. HTTP 200. | Used as a cross-check of the same wording. The quoted file is the jbburnett PDF. |

## Opened, used for paraphrase or metadata, not quoted

| URL | Notes |
|-----|--------|
| https://api.stackexchange.com/2.3/questions/29755?site=philosophy&filter=withbody | Official Stack Exchange API, HTTP 200. Confirmed `question_id` 29755, title “How can an uneducated but rational person differentiate between science and religion?”, `owner.display_name` Alexander S King, `creation_date` 1447958111, canonical link as `source_url`. |
| https://philosophy.stackexchange.com/questions/29755/how-can-an-uneducated-but-rational-person-differentiate-between-science-and-reli | Canonical public page (used as `source_url`). Simple curl/urllib from this environment returned HTTP 403. A WebFetch of the same URL also returned the question body; Wayback HTML was also retrieved (HTTP 200). Forum answers are not quoted as scholarly evidence. Identity is taken from the API, not invented. |
| https://web.archive.org/web/2024/https://philosophy.stackexchange.com/questions/29755/how-can-an-uneducated-but-rational-person-differentiate-between-science-and-reli | Wayback HTML of the question page (HTTP 200). Backup for existence of the thread. |
| https://plato.stanford.edu/entries/popper/ | SEP “Karl Popper,” author Stephen Thornton; first published 13 Nov 1997, substantive revision 31 Jul 2026. Full HTML, HTTP 200. Used for the Einstein-versus-Marx/Freud/Adler contrast and for bibliographic framing of falsifiability. Not quoted verbatim in `quotes:`. |

## Failed or discarded

| URL | Result |
|-----|--------|
| Live curl of the Stack Exchange HTML page (same canonical URL) | HTTP 403 to simple curl. Identity confirmed via the official API instead. |
| https://caspar.bgsu.edu/~courses/4510/Classes/48A078B0-8402-4995-9161-A2C418612C75_files/Gould_97.pdf | Fetch returned no body (size 0). Not used. |
| https://www.stephenjaygould.org/library/gould_noma.html (live) | Redirected to the site homepage, not the essay. The 2017 Wayback snapshot and the jbburnett PDF were used instead. |
| Karl Popper, *Logik der Forschung* / *The Logic of Scientific Discovery*; *Conjectures and Refutations* (including the 1962, 39 passage Hansson cites) | Books not opened this run. Popper is quoted only as he appears inside the opened SEP entry, and that locator is identified as Hansson’s citation, not as a checked book page. |
| Thomas Kuhn, *The Structure of Scientific Revolutions*, and Kuhn 1974 as cited by Hansson | Not opened. Kuhn’s puzzle-solving contrast with Popper is paraphrased only from SEP §4.4. |
| Ian Barbour, Alvin Plantinga 2011, Alister McGrath POMA, and other books named in the Religion and Science entry | Not opened. Mentioned only as the SEP entry describes them, with no page numbers or quotations from those books. |

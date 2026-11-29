# Sources opened for 2026-11-30-phil-free-will

## Quoted (verbatim excerpts used in the answer)

| URL | What was opened | Quoted? |
|-----|-----------------|---------|
| https://personal.lse.ac.uk/ROBERT49/teaching/ph103/pdf/Frankfurt1969.pdf | Harry G. Frankfurt, “Alternate Possibilities and Moral Responsibility,” *The Journal of Philosophy* 66(23) (4 Dec. 1969), 829–839. HTTP 200, valid 12-page PDF (1,138,957 bytes), a JSTOR scan whose text layer is only the cover sheet. Pages were rendered with `pdftoppm` and OCR’d with Tesseract; the quoted sentences were then checked against the page images. Closing affiliation line: “The Rockefeller University.” | Yes: the statement of the principle of alternate possibilities on p. 829; the two-sentence denial spanning pp. 829–830 (“But the principle of alternate possibilities is false…”). The revised principle on p. 838 and the coercion discussion were paraphrased. |
| https://davidhume.org/texts/e/8 | Hume Texts Online edition of *An Enquiry concerning Human Understanding*, Section 8, “Of Liberty and Necessity.” HTTP 200. The index page https://davidhume.org/texts/e/ (also HTTP 200) labels the work “(1748, 1777).” Paragraph numbers and SBN locators are printed in the opened text (e.g. E 8.23, SBN 95). | Yes: the definition of liberty / “hypothetical liberty” in E 8.23, SBN 95, including the 1777 spelling *chuse*. Surrounding reconciling-project sentences and the later remarks on morality (E 8.26–8.30) were paraphrased. |
| https://andrewmbailey.com/pvi/Consequence_Argument.doc | Peter van Inwagen, “The Consequence Argument,” posted on the author’s collected-papers page (Andrew M. Bailey). HTTP 200, `Content-Type: application/msword`, 39,936 bytes. Converted with LibreOffice. The essay presents the informal sketch as the brief statement he gave in “a book I once wrote about free will,” as a prelude to more careful formulations; the 1983 book itself was not opened. | Yes: the three-sentence informal sketch of the Consequence Argument at the opening of the essay. The later “untouchable proposition” apparatus and the remark that the Conditional Rule is the usual weak point were paraphrased. Footnote 1’s bibliographic detail did not survive the .doc-to-text conversion and was **not** invented. |

## Opened, used for paraphrase or metadata, not quoted

| URL | Notes |
|-----|--------|
| https://andrewmbailey.com/pvi/How_to_Think_About_Free_Will.pdf | van Inwagen, “How to Think about the Problem of Free Will,” *Journal of Ethics* 12 (2008): 327–341. HTTP 200, valid PDF. Used for the printed affiliation “Department of Philosophy, University of Notre Dame, Notre Dame, IN 46556, USA,” the sentence “I am an incompatibilist,” and the reference-list entry for *An Essay on Free Will* (Oxford: Clarendon Press, 1983). No quotation taken. |
| https://andrewmbailey.com/pvi/ | Author’s papers index, HTTP 200. Used to locate the Consequence Argument file and the 2008 PDF. |
| https://plato.stanford.edu/entries/freewill/ | SEP entry “Free Will,” first published 7 Jan 2002; substantive revision 3 Nov 2022. HTTP 200. Copyright line names Timothy O’Connor (`toconnor@iu.edu`) and Christopher Franklin (`cefranklin@gcc.edu`). Used to report the entry’s opening survey (control over one’s actions; open questions about freedom to do otherwise and self-determination) and as reference [4]. No verbatim quotation. Institutional job titles were not stated on the page and were not invented. |
| https://plato.stanford.edu/entries/compatibilism/ | SEP entry “Compatibilism,” first published 26 Apr 2004; substantive revision 16 Apr 2024. HTTP 200. Authors in the copyright line: Michael McKenna, D. Justin Coates. Opened to locate the taxonomy; not cited as a numbered reference and not quoted. |
| https://api.stackexchange.com/2.3/questions/966?site=philosophy | Official API without `filter=withbody`, HTTP 200 on a later try (an earlier `withbody` request returned 400/502 throttle, then 429). Confirmed `question_id` 966, title, `owner.display_name` Speldosa, creation date 2011-08-05, score 47, 13 answers, 9,690 views. |
| https://api.stackexchange.com/2.3/questions/966/answers?site=philosophy&filter=withbody&sort=votes | Official API, HTTP 200, 13 answers. Read for orientation only; not quoted as scholarly evidence. |
| WebFetch of https://philosophy.stackexchange.com/questions/966/what-are-the-necessary-conditions-for-an-action-to-be-regarded-as-a-free-choice | Succeeded and supplied the full question body (the asker wants necessary conditions, possibly a formal/mathematical implementation in some possible world, and contrasts this with a precise definition of determinism). Direct `curl` of the same HTML returned HTTP 403 (Cloudflare). The public URL remains the `source_url`. |
| https://personal.lse.ac.uk/robert49/teaching/ph103/pdf/vaninwagen1974.pdf | van Inwagen, “The Incompatibility of Free Will and Determinism” (1974). HTTP 200, valid PDF, text extracted. Opened as a legally posted early statement of the incompatibility argument; the draft quotes the later informal “Consequence Argument” sketch instead, so this file is not a numbered citation. |

## Failed or discarded

| URL | Result |
|-----|--------|
| https://philpapers.org/archive/FRAAPA-8.pdf | HTTP 403, HTML error page. |
| http://www.lawandphilosophy.org/frankfurtalternate.pdf | HTTP 500, empty body. The LSE teaching PDF above was opened instead. |
| `https://api.stackexchange.com/2.3/questions/966?site=philosophy&filter=withbody` | First call HTTP 400; a later metadata-only call hit 429 / throttle (“too many requests… available in 13884 seconds”). Author and title were confirmed by the unfiltered API and by WebFetch. |
| Direct `curl` of the Philosophy SE HTML page | HTTP 403, Cloudflare. Identity and body confirmed via API + WebFetch as above. |
| van Inwagen, *An Essay on Free Will* (Oxford: Clarendon Press, 1983) | Not opened this run. The informal sketch is quoted only as van Inwagen restates it in the opened “Consequence Argument” essay, without invented 1983 page numbers. |
| Frankfurt, “Freedom of the Will and the Concept of a Person” (1971); Fischer & Ravizza on reasons-responsiveness; hard-determinist monographs (e.g. Pereboom) | Not opened. Identification / reasons-responsiveness / hard determinism are mentioned only as unverified later directions, not as quoted views. |
| https://davidhume.org/about/ | HTTP 404. Edition labelling was taken from the opened texts index instead. |

# Sources opened for 2026-11-30-psych-spaced

## Quoted (verbatim excerpts used in the answer)

| URL | What was opened | Quoted? |
|-----|-----------------|---------|
| https://escholarship.org/content/qt3rr6q10c/qt3rr6q10c.pdf | Cepeda, Pashler, Vul, Wixted, and Rohrer, “Distributed Practice in Verbal Recall Tasks,” *Psychological Bulletin* 132(3) (2006), 354–380. HTTP 200, PDF. A second copy at https://wixtedlab.ucsd.edu/publications/wixted/Cepeda_et_al_(2006).pdf was also opened (HTTP 200, 27-page PDF) and used to cross-check wording and pagination. | Yes: the “Summary” paragraph on spaced vs massed benefits, lag, and the drop-off after a relatively long ISI (about pp. 370–371). Abstract statistics (839 assessments, 317 experiments, 184 articles) and the educational-implications 15% figure were paraphrased, not quoted. |
| https://learninglab.psych.purdue.edu/downloads/2006/2006_Roediger_Karpicke_PsychSci.pdf | Roediger and Karpicke, “Test-Enhanced Learning,” *Psychological Science* 17(3) (2006), 249–255. HTTP 200, PDF. Duplicate copies also opened from ECU and Hendrix institutional URLs (both HTTP 200) for confirmation. | Yes: the complete abstract (p. 249). Experiment 1–2 percentages were paraphrased with the sample sizes stated in the paper. |
| https://web.williams.edu/Psychology/Faculty/Kornell/Publications/Kornell.2009b.pdf | Kornell, “Optimising Learning Using Flashcards,” *Applied Cognitive Psychology* 23 (2009), 1297–1317. HTTP 200, PDF. Author affiliation on the first page: Department of Psychology, University of California, Los Angeles. | Yes: the complete Summary/abstract (p. 1297). Experiment-level means, *d* values, and the combined 70-participant 90%/72% figures were paraphrased from the results and general-discussion sections. |

## Opened, used for paraphrase or metadata, not quoted

| URL | Notes |
|-----|--------|
| https://api.stackexchange.com/2.3/questions/480?site=psychology&filter=withbody | Official Stack Exchange API, HTTP 200 on retry after an earlier rate-limit. Confirmed `question_id` 480, title matching `title_en`, `owner.display_name` Chris S (`user_id` 426), creation 2012-02-22 19:11:57 UTC, canonical link used as `source_url`. |
| https://api.stackexchange.com/2.3/questions/480/answers?site=psychology&filter=withbody&sort=votes | Official API, HTTP 200. Two answers (Zelda; Andy DeSoto) were read for orientation and literature pointers only; not quoted. |
| https://archive.org/download/memorycontributi00ebbiuoft/memorycontributi00ebbiuoft.pdf | 1913 Ruger & Bussenius translation of Ebbinghaus, *Memory* (1885). HTTP 200, 142-page PDF (Teachers College Educational Reprints). The comparison of 38 distributed vs 68 massed repetitions for a 12-syllable series (about pp. 88–89 of this edition) was paraphrased in the milestone; not quoted, because Ebbinghaus is used only as historical background. |
| https://archive.org/details/memorycontributi00ebbiuoft | Internet Archive item page, HTTP 200. Used as the reference landing URL. |
| https://en.wikisource.org/wiki/Memory:_A_Contribution_to_Experimental_Psychology | Wikisource copy, HTTP 200. Consulted only to locate the public-domain edition; quotations/paraphrase follow the Internet Archive 1913 PDF. |
| https://doi.org/10.1037/0033-2909.132.3.354 | Cepeda DOI landing, HTTP 200 but login/HTML only, not full text. Full text taken from the eScholarship and Wixted Lab PDFs. |
| https://doi.org/10.1111/j.1467-9280.2006.01693.x | Roediger & Karpicke DOI; resolved to Sage and returned HTTP 403. Full text taken from the Purdue PDF. |

## Failed or discarded

| URL | Result |
|-----|--------|
| First attempt at the Psychology SE question API | HTTP 200 body with `error_message` “too many requests from this IP”; retried later successfully. Answers had already been retrieved. |
| Live HTML of https://psychology.stackexchange.com/questions/480/... | Not relied on (Cloudflare often blocks). Identity confirmed via the official API. |
| http://www.pashler.com/Articles/Cepeda_etal_PsychBull2006.pdf and https://www.pashler.com/Articles/Cepeda_etal_PsychBull2006.pdf | HTTP 500 / 404. Superseded by the Wixted Lab and eScholarship PDFs. |
| https://wixtedlab.ucsd.edu/publications/wixted/Cepeda_et_al._2006.pdf (underscore, no parentheses) | HTTP 404. The working filename uses parentheses: `Cepeda_et_al_(2006).pdf`. |
| https://psycnet.apa.org/fulltext/2006-08435-004.pdf | HTTP 200 HTML login page, not a PDF. |
| https://learninglab.psych.purdue.edu/downloads/2006_Roediger_Karpicke_PsychSci.pdf (old path without `/2006/`) | HTTP 404. Working path is `/downloads/2006/2006_Roediger_Karpicke_PsychSci.pdf`. |
| https://memory.wustl.edu/wp-content/uploads/2018/07/RoedigerKarpicke2006_PsychSci.pdf | Transfer error / failed in this run. |
| https://sites.williams.edu/nk2/files/2011/08/Kornell.2009b.pdf | HTTP 403. The web.williams.edu copy succeeded. |
| https://journals.sagepub.com/doi/pdf/10.1177/1529100612453266 (Dunlosky et al. 2013) | HTTP 403. Not used. Other guessed Dunlosky institutional URLs failed or were not the paper. The draft does not rely on this review. |
| Karpicke & Roediger flashcard papers mentioned in a Stack Exchange answer (2007/2008) | Not opened. No numbers from those papers are used. |

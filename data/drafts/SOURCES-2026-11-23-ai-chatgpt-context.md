# Sources opened for 2026-11-23-ai-chatgpt-context

## Quoted (verbatim excerpts used in the answer)

| URL | What was opened | Quoted? |
|-----|-----------------|---------|
| https://ai.stackexchange.com/questions/38150/how-does-chatgpt-retain-the-context-of-previous-questions | Full question and both answers (WebFetch). Asked 2022-12-04 by milez; accepted self-answer by milez, later edited 2023-02-18. | Yes, the sentence “So, all of the context is actually in the prompt.” from the first version of the self-answer. The later summarization/retrieval hypotheses were paraphrased only. |
| https://developers.openai.com/api/docs/guides/conversation-state | OpenAI API documentation page (WebFetch). The `.md` sibling https://developers.openai.com/api/docs/guides/conversation-state.md was also opened and used to copy the same sentences cleanly. | Yes, the sentence beginning “While each text generation request is independent and stateless…”. The definition “A context window describes the total tokens…” was used for paraphrase and the definitions entry, not as a block quotation. |
| https://help.openai.com/en/articles/20001639-why-does-chatgpt-say-context-window-full-or-chat-memory-full | OpenAI Help Center, opened 2026-11-23 (page said it was updated “14 hours ago”). | Yes, “Your messages and ChatGPT’s replies both take up space, so a few long exchanges can fill a chat.” and “Deleting saved memories won’t make more room in the chat.” |
| https://help.openai.com/en/articles/8590148-memory-in-chatgpt | OpenAI Help Center, opened 2026-11-23 (page said it was updated “12 hours ago”). | Yes, the Overview sentence on remembering preferences/details, and the Saved memories sentence on storage being separate from chat history. |
| https://arxiv.org/pdf/1706.03762 | arXiv:1706.03762v7 (2 Aug 2023), 15 pages, downloaded and extracted with `pdftotext`. Valid PDF. | Yes, the Introduction definition of self-attention (p. 2) and the Table 1 discussion in §4 (pp. 6–7). |
| https://arxiv.org/pdf/2005.14165 | arXiv:2005.14165v4 (22 Jul 2020), downloaded and extracted. Valid PDF. | Yes, the abstract sentence that GPT-3 is applied without gradient updates or fine-tuning. The in-context-learning definition and `n_ctx = 2048` were used in paraphrase, with locators in the prose. |
| https://arxiv.org/pdf/2307.03172 | arXiv:2307.03172v3 (20 Nov 2023), 18 pages, downloaded and extracted. Acknowledgments mention a TACL action editor; the TACL official page was not opened, so no volume/pages were written. | Yes, the abstract sentences on position-dependent degradation and the beginning/middle/end pattern. The §7 Conclusion was opened and used for paraphrase. |

## Opened, used for paraphrase or metadata, not quoted

| URL | Notes |
|-----|--------|
| (none beyond the seven above; all primary sources were also quoted or, for some sentences, only paraphrased from the same opened files) | The API docs’ context-window definition and GPT-3’s `n_ctx = 2048` / in-context-learning definition were paraphrased from the opened PDFs/pages listed above. |

## Failed or discarded

| URL | Result |
|-----|--------|
| Older OpenAI FAQ mentioned in milez’s 2022 self-answer (the “approximately 3000 words” figure) | Not located and not opened this run. That number was not used. |
| A dedicated KV-cache paper (e.g. Pope et al., or similar) | Not opened. KV cache is mentioned only in `open_parts` as a common inference technique that was not verified as a ChatGPT implementation detail. |
| TACL official HTML/PDF for Liu et al. | Not opened; the arXiv v3 PDF was used instead, and the citation does not invent journal pagination. |

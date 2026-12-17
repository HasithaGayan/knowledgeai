# KnowledgeAI portfolio verification

The media was recorded in the local application using fictional documents and notes. The checks below distinguish model dispatches from deterministic application behavior and earlier fixture tests.

| Check | Verified result |
| --- | --- |
| Typo in a question about the Visitor procedure | **Facilities team**, supported by the exact PDF passage, “Review owner: Facilities team.” |
| Shortened Cedar Annex Revision 2 title | **11 credits**, supported by the exact passage from Revision 2. |
| Saved-conversation arithmetic | The mean was **6 minutes**, **1 minute above** the 5-minute target. The application computed both results deterministically. |
| Mathematical display | A labeled fixed-input browser fixture rendered **(4 + 6 + 8) / 3 = 6** as a stacked MathML fraction. |
| Study Brief | Local **Qwen3 0.6B** assigned the three notes to findings, actions and deadlines, and open items. The application kept the excerpts verbatim, calculated **6.0**, and left the draft awaiting review. |

![Study Brief with model-selected groups, the verified 6.0 average, and awaiting-review status](study-brief.png)

The verification ledger records **four local embedding dispatches and one local chat dispatch**, with no provider retries. The two Q&A checks used real embeddings. The Study Brief used the one chat call for grouping. The saved arithmetic and MathML checks consumed no model requests. An earlier Study Brief take used a labeled fallback after a local pre-dispatch check stopped the model call. The later recorded take reached the model and showed model-selected groups.

Earlier engineering verification recorded **1,151 offline Python tests** and **20 Chrome fixture check groups**. The fixture checks exercised the browser with simulated responses. These counts describe the earlier local verification run.

The final Study Brief is one synthetic example. The scoped checks do not establish general RAG accuracy, independent human validation, hosted AI qualification, or production readiness. The production AI release gate remains closed.

[Back to the project README](../../README.md)

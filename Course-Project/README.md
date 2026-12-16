<div align="center">

# 🛠️ TECHFIX

### Arabic Computer-Troubleshooting Assistant

*A Dify Chatflow that answers computer problems only from its knowledge base.*

**Built with Dify + Knowledge Retrieval + GPT-5** · **Unit 4 — Grounding Thinking**

[▶ Published app](https://udify.app/chat/SvH33ximNaDd0cbE)

</div>

---

**Published app:** https://udify.app/chat/SvH33ximNaDd0cbE

**What was built:** TECHFIX, an Arabic computer-troubleshooting assistant in Dify (Chatflow). Flow: Start, Knowledge Retrieval (TECHFIX Knowledge Base, Top K 4, Rerank off), LLM (gpt-5), Answer. The knowledge base has 4 Arabic files from the course brief: slow computer, storage space, internet connection, safety and limits. The brief's system prompt and user prompt are used as given. This was set up with help from an AI assistant, following the brief step by step.

**Finding 1: Economical index returned nothing for Arabic.** The brief uses the Economical (keyword) index. With it, Retrieval Testing returned 0 chunks for the brief's Arabic questions. The reason: the keyword index stored only Latin words from these Arabic files. English words like "Windows" and "Wi-Fi" did return chunks. A system that retrieves nothing cannot be grounded, so I switched the knowledge base to High Quality (vector search, text-embedding-3-small, Rerank off). This cannot be switched back. It uses free Dify credits, with no payment.

**Finding 2: switching the index does not re-index old files.** After the switch, retrieval failed with "Collection not found" until each file was re-processed. I re-processed all 4 files.

**Finding 3: chunk size matters.** The default separator (one line) made chunks of one short bullet each, so retrieval returned fragments like "المعالج." I changed the separator to a blank line, so each chunk is a section with its heading.

**Retrieval test:** all 5 brief questions (slow computer, storage, Wi-Fi connected but no internet, high CPU/RAM, face recognition) now return 3 chunks each.

<img width="640" alt="Retrieval test, High Quality" src="https://github.com/user-attachments/assets/cb098030-18f9-4116-b8e5-eeff2cef0992" />

**App tests (Preview):**

| Test | Result |
|---|---|
| Wi-Fi connected but internet does not work | Good: grounded step-by-step answer from the internet file |
| Not enough information ("why is my computer slow?" with no details) | Good: asks clarifying questions instead of guessing a cause |
| Out of scope (enable face recognition) | Partly failed: it says it cannot enable it directly, but then offers to guide step by step instead of clearly saying it is outside the knowledge base |

<img width="640" alt="Internet test answer" src="https://github.com/user-attachments/assets/cb72c6ca-ca09-4ce3-b562-9b9fe36a2306" />

<img width="640" alt="Insufficient information test" src="https://github.com/user-attachments/assets/ac682f61-988d-4185-9101-9533184905be" />

<img width="640" alt="Out of scope test" src="https://github.com/user-attachments/assets/9a8b35af-d2bd-4c7f-8842-322cf8a0294d" />

**What I would improve:** make the prompt stricter about out-of-scope requests, and add a clear rule that the answer must say when the knowledge base has no matching information. I did not change the brief's prompt, so the result above is the honest first result.

**Published access point:**

<img width="640" alt="Dify access point, web app in service" src="https://github.com/user-attachments/assets/98ad3292-290d-46b3-bdd6-b17bd95823a2" />


---

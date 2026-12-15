![Murat Uyar · AI engineering and cloud automation · Bremen, Germany](profile-banner.svg)

I build tools that turn emails and PDFs into records people can check and use. I work with **Python** and **Microsoft Power Platform** in Bremen, Germany. I’m also pursuing a master’s in computer science at the **University of Bremen**, where I study how language models write code in languages with few training examples.

## At work

**IT working student · Joh. Gottfr. Schütte GmbH & Co. KG**  
Bremen, Germany · Since August 2026

I build assistants and agents for internal use in **Microsoft Copilot Studio**. I use **Power Apps** to turn manual processes into internal tools and **Power Automate** to connect the steps people would otherwise repeat by hand.

## Selected projects

### [FlowDesk AI · Freight request automation](https://flowdesk-logistik.kind-curry-8445.chatgpt.site/#demo-en)

[![FlowDesk AI demo · 15 pallets from Bremen to Cologne, 6,750 kg](flowdesk-preview.svg)](https://flowdesk-logistik.kind-curry-8445.chatgpt.site/#demo-en)

[**Take the one-minute tour**](https://flowdesk-logistik.kind-curry-8445.chatgpt.site/#demo-en) · [**Deutsche Demo**](https://flowdesk-logistik.kind-curry-8445.chatgpt.site/#demo) · [**Open the inbox**](https://flowdesk-logistik.kind-curry-8445.chatgpt.site/)

A dispatcher needs a price for shipping 15 pallets from Bremen to Cologne. The customer left out the weight. FlowDesk flags the gap and drafts a question for review. When the customer replies, the dispatcher confirms **6,750 kg** on the original request. The demo uses fictional messages and sends no email.

- **[Match a reply](https://flowdesk-logistik.kind-curry-8445.chatgpt.site/#antwort)** · In a second example, change the sender address or shipment reference to see what stops an update. A confirmed weight replaces the draft and clears any previous approval.
- **[Check the evidence](https://flowdesk-logistik.kind-curry-8445.chatgpt.site/#sprachmodell)** · I trained a classifier on 2,800 synthetic German messages to identify pickup, delivery and cargo. An optional on-device language model can suggest missing values on supported browsers. Each additional suggestion needs a matching text passage and a human decision.
- **[Inspect the eight misses](https://flowdesk-logistik.kind-curry-8445.chatgpt.site/#ki-test)** · All eight fields matched the expected values in **136 of 144 synthetic development cases** with rules and the classifier, compared with **84 using rules alone**. The remaining routes need confirmation. This test excludes the optional language model.

`JavaScript` · `PDF.js` · `Logistic regression` · `Node.js`

### [Parliamentary Protocol AI ↗](https://github.com/uyar1/parliamentary-protocol-ai)

From a recording of a Bremen Parliament session to a transcript and a summary by topic. I worked on the backend that connects WhisperX transcription with multi-stage summarization.

`Python` · `FastAPI` · `WhisperX` · `Docker`

### [Document Q&A ↗](https://github.com/uyar1/document-qa-rag)

Upload a PDF and ask it a question. The app searches for relevant passages in ChromaDB and sends them to Claude as context for the answer. I deployed the containerized service on AWS.

`FastAPI` · `ChromaDB` · `Claude` · `AWS`

## Research · Can a small model learn EvoAl?

*Bachelor's thesis · University of Bremen · July 2026*

I fine-tuned **Qwen3-4B** with LoRA on an **RTX 4060 with 8 GB of VRAM**. To teach it EvoAl, a family of domain-specific languages, I built 7,500 training examples from grammars and sample files. Correcting a recurring error in the training data improved the model's parser results.

![The EvoAl parser accepted 36 of 50 generated files in v3 and 44 of 50 in v3.1, an increase from 72% to 88%.](evoal-results.svg)

**Would the generated code run?** All three end-to-end workflow tests failed. One exposed a syntax error. In the other two, the model reproduced training examples instead of following the request.

I also studied computer science and operations research at **Boğaziçi University** in Istanbul during an Erasmus+ semester.

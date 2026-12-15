![Murat Uyar · AI engineering and cloud automation · Bremen, Germany](profile-banner.svg)

I build tools that turn emails and PDFs into records people can check and use. I work with **Python** and **Microsoft Power Platform** in Bremen, Germany. I’m also pursuing a master’s in computer science at the **University of Bremen**, where I study how language models write code in languages with few training examples.

## At work

**IT working student · Joh. Gottfr. Schütte GmbH & Co. KG**  
Bremen, Germany · Since August 2026

I build assistants and agents for internal use in **Microsoft Copilot Studio**. I use **Power Apps** to turn manual processes into internal tools and **Power Automate** to connect the steps people would otherwise repeat by hand.

## Selected projects

### [FlowDesk AI · Freight request automation ↗](https://flowdesk-logistik.kind-curry-8445.chatgpt.site)

[![FlowDesk AI demo · 15 pallets from Bremen to Cologne, 6,750 kg](flowdesk-preview.svg)](https://flowdesk-logistik.kind-curry-8445.chatgpt.site)

A customer wants a quote for 15 pallets from Bremen to Cologne. The email leaves out the total weight. I built FlowDesk to flag the gap, draft a follow-up for review and keep the reply with the original request.

[**Try the interactive demo**](https://flowdesk-logistik.kind-curry-8445.chatgpt.site) · Select **Demo starten** for the guided tour in German. A simulated reply adds the missing 6,750 kg. Importing the same request again opens the existing record.

I trained a classifier on 2,800 synthetic freight requests. It suggests pickup locations, destinations and cargo from German emails and text-based PDFs in the browser. Rules handle dates, quantities and contact details. Replies use templates and require human review. The demo sends no email.

[**Run the comparison**](https://flowdesk-logistik.kind-curry-8445.chatgpt.site/#ki-test) · On 144 synthetic development cases, all eight fields matched the expected values in **136 cases with the classifier** and **84 with rules alone**. The eight remaining requests need a dispatcher to confirm the route.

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

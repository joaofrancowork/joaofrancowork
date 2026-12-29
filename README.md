<div align="center">

# Hey, I'm João 👋

### AI Engineer · Agents, RAG and evaluation

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&pause=1200&color=6C9BD1&center=true&vCenter=true&width=480&lines=builds+AI+agents+and+RAG+pipelines;tests+them+before+anyone+relies+on+them;co-founder+of+ELEVA;cares+about+what+happens+after+the+demo)](https://joaopgfranco.pt)

[![Website](https://img.shields.io/badge/joaopgfranco.pt-visit-6C9BD1?style=flat&logo=safari&logoColor=white)](https://joaopgfranco.pt)
[![CV in English](https://img.shields.io/badge/CV-English-2F6F4F?style=flat)](https://joaopgfranco.pt/assets/CV_JoaoPedroFranco_UXUI_AI_Engineer_EN.pdf)
[![CV em português](https://img.shields.io/badge/CV-Portugu%C3%AAs-2F6F4F?style=flat)](https://joaopgfranco.pt/assets/CV_JoaoPedroFranco_UXUI_AI_Engineer_PT.pdf)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-connect-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/joaopgfranco/)
[![Email](https://img.shields.io/badge/Email-say%20hi-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:joaofrancowork@gmail.com)

</div>

I build LLM applications in Python and TypeScript: agents that use tools, retrieval over company documents, and the tests that show whether they work. I co-founded [ELEVA](https://www.eleva-ai.pt/), where we help businesses cut down manual work. There I built our booking system and 14 voice agents, and I'm now building property management software with my co-founder.

I came to engineering from UX/UI design, so I also build the screens where people review what an agent did. I work with Claude Code every day: I set the problem, the design and the evaluation, and review the code.

## AI engineering

Every project here has tests and CI, and the README explains the decisions and the limits.

| Project | The short version | Stack |
|---|---|---|
| [**Multi-agent sales assistant**](https://github.com/joaofrancowork/multi-agent-sales-assistant) | Three Claude agents research a company, qualify it and draft the outreach email. A person decides whether anything gets sent. The public demo runs offline with fictional leads. | Python · Claude · Tool use |
| [**RAG docs assistant**](https://github.com/joaofrancowork/rag-docs-assistant) | Answers questions over PDFs with hybrid search (keyword plus dense), reranking and a choice of Claude or OpenAI. Comes with an evaluation harness so I can see where retrieval goes wrong. | Python · RAG · FastAPI · Docker |
| [**MCP server toolkit**](https://github.com/joaofrancowork/mcp-server-toolkit) | Gives agents safe access to data: read-only SQL, sandboxed files, SSRF-safe fetch and an audit log. Tested against injection-driven attacks. | TypeScript · MCP · Docker |
| [**Crivo**](https://github.com/joaofrancowork/crivo) | Security tests for AI agents. 28 attacks and 6 ordinary customers show what each defence is worth, and what it costs. [Open the demo](https://joaofrancowork.github.io/crivo/). | Python · FastAPI · React |
| [**Lead scoring**](https://github.com/joaofrancowork/lead-scoring-ml) | A random split says ROC-AUC 0.81. Tested on later data, the same pipeline scores 0.56 to 0.59. Shows how to catch that before production, and how to monitor drift after it. | Python · scikit-learn · MLflow · FastAPI |
| [**LoRA fine-tuning lab**](https://github.com/joaofrancowork/llm-finetune-lab) | Fine-tuned Qwen2.5-0.5B with LoRA for intent classification on Banking77. Accuracy went from 15.5% zero-shot to 90.8%, next to a 91.0% TF-IDF baseline. For fixed labels like these, I'd start with the simpler model. | Python · PyTorch · LoRA |
| [**Dispatch**](https://github.com/joaofrancowork/dispatch-lab) | Routes maintenance requests to the right trade in Portuguese and English, and lets you inspect the evidence behind each decision. On 32 synthetic requests, adding a review rule removed 11 wrong assignments, at the cost of sending six valid requests to a person. [Try the inspector](https://joaofrancowork.github.io/dispatch-lab/). | JavaScript · React · FastAPI · Qdrant |

## Products

Designed and built from start to finish. The first three run in your browser without an account.

| Project | The short version | Stack |
|---|---|---|
| [**Ronda**](https://github.com/joaofrancowork/ronda) | Shift handover for hospital wards, where every sentence points at the record it came from. [Open the demo](https://joaofrancowork.github.io/ronda/). | TypeScript · React · PostgreSQL · Claude |
| [**Acerto**](https://github.com/joaofrancowork/acerto) | Bank reconciliation that explains every match and posts it to a double-entry ledger. When two invoices fit equally well, it says so. [Open the demo](https://joaofrancowork.github.io/acerto/). | TypeScript · React · Node.js · PostgreSQL |
| [**Intervalo**](https://github.com/joaofrancowork/intervalo) | A football tactics board that shows who controls the pitch while you drag your players. [Open the board](https://joaofrancowork.github.io/intervalo/). | TypeScript · React · Web Workers · Python |
| [**Voice demo generator**](https://github.com/joaofrancowork/voice-demo-generator) | Turns a script into a narrated product demo video. Whisper checks the narration against the script and lines up the captions. It's the kind of tool I built for prospecting at ELEVA. | Python · ElevenLabs · Whisper · ffmpeg |

## Small browser experiments

Plain JavaScript with no build step. Nothing you open in them leaves your device.

| Project | The short version | Stack |
|---|---|---|
| [**Traço**](https://github.com/joaofrancowork/traco) | Guesses what you are drawing after every stroke. The network got 2,037 of 2,400 unseen sketches right in Chrome. [Draw something](https://joaopgfranco.pt/projects/traco/index.html?lang=en). | Python · scikit-learn · Canvas |
| [**Lado B**](https://github.com/joaofrancowork/lado-b) | Finds the four sounds closest to yours, by tone or by rhythm. [Pick a sound](https://joaopgfranco.pt/projects/lado-b/index.html?lang=en). | Web Audio · DSP · k-NN |
| [**Tinta**](https://github.com/joaofrancowork/tinta) | Turns a photo into a palette, a poster and CSS variables. [Open a picture](https://joaopgfranco.pt/projects/tinta/index.html?lang=en). | OKLab · K-means · Canvas |
| [**Margem**](https://github.com/joaofrancowork/margem) | Highlights the central sentences of a text, and only uses the author's words. [Paste a text](https://joaopgfranco.pt/projects/margem/index.html?lang=en). | TF-IDF · TextRank |

There's more in my [repositories](https://github.com/joaofrancowork?tab=repositories), including a [movie recommender](https://github.com/joaofrancowork/recommender-system).

## The toolkit

**AI engineering**: Claude, OpenAI and Gemini APIs, agents and tool calling, multi-agent orchestration, MCP, RAG, Qdrant, Chroma, evals, guardrails, MLflow, fine-tuning with LoRA, ElevenLabs, Whisper.

**Code**: Python, TypeScript, JavaScript, HTML / CSS, React, Node.js, FastAPI, PostgreSQL, Supabase, pandas, scikit-learn, Vitest, Playwright, pytest, Docker, Git / GitHub.

**Automation**: n8n, Twilio, ffmpeg.

**Design**: Figma, Framer, Webflow, UI for web and mobile, prototyping, design systems, branding.

---

<div align="center">

If you're building something with AI or just want to talk shop, I'd like to hear from you: [joaofrancowork@gmail.com](mailto:joaofrancowork@gmail.com)

</div>

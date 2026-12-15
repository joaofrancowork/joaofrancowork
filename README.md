# Hey, I'm João 👋

### Product Designer → AI Engineer

[![AI agents, retrieval and evaluation](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=16&duration=2800&pause=1600&color=3584D6&width=460&height=30&lines=Building+agents+for+small+businesses.;Testing+what+happens+when+they+get+it+wrong.)](https://github.com/joaofrancowork/rag-docs-assistant#evaluation)

[![Portfolio](https://img.shields.io/badge/Portfolio-24292f?style=flat-square&logo=framer&logoColor=white)](https://joaofranco.framer.website) [![ELEVA](https://img.shields.io/badge/ELEVA-c4f56b?style=flat-square&logoColor=black)](https://www.eleva-ai.pt/) [![Email](https://img.shields.io/badge/Email-0969da?style=flat-square&logo=gmail&logoColor=white)](mailto:joaofrancowork@gmail.com)

I'm an AI engineer based in Lisbon 🇵🇹 and co-founder of [ELEVA](https://www.eleva-ai.pt/). I started in design, working on everything from websites to campaigns for Rock in Rio Lisboa. These days I build AI assistants for small businesses.

*“Actually, can we do Friday instead?”* A short message to a clinic hides a design problem I love. How does an assistant find the right appointment, check availability and keep the original slot until the patient confirms? At ELEVA I design those conversations, write the prompts and test each release.

## [Dispatch Lab](https://github.com/joaofrancowork/dispatch-lab) · [Try it live ↗](https://joaofrancowork.github.io/dispatch-lab/)

Can a building manager automate maintenance requests without sending the wrong team? Type a request in Portuguese or English, switch the routing rule and inspect the evidence. On 32 synthetic cases, the guarded rule cut wrong dispatches from 11 to 0 but deferred six valid requests. [Replay the errors](https://joaofrancowork.github.io/dispatch-lab/#evaluation) to see why the release check still says **HOLD**.

**React · Python · FastAPI · Docker · Qdrant** · [Test runs](https://github.com/joaofrancowork/dispatch-lab/actions)

## Selected projects

| Project | What it does | Stack |
| :--- | :--- | :--- |
| **[Document Q&A](https://github.com/joaofrancowork/rag-docs-assistant)** | Answers questions about PDFs, cites the page and can decline to answer. I tested five retrieval setups on 32 questions, including three with no answer. | Python · FastAPI · BM25 · Docker |
| **[Sales agents](https://github.com/joaofrancowork/multi-agent-sales-assistant)** | Three agents research a business, qualify it and draft an email for human review. The ELEVA workflow behind this demo scored 199 Portuguese businesses. You can replay the public version offline with fictional leads. | Claude · Python · Tool calling |
| **[Intent routing](https://github.com/joaofrancowork/llm-finetune-lab)** | Compares a small language model with a linear classifier across 77 support intents. All three runs use the same 3,080 test messages. | Qwen · LoRA · PyTorch · scikit-learn |
| **[MCP toolkit](https://github.com/joaofrancowork/mcp-server-toolkit)** | Gives agents read-only SQL, CSV profiling and JSON queries. Tests check what happens when untrusted content tries to steer a tool call. | TypeScript · MCP |
| **[Voice demos](https://github.com/joaofrancowork/voice-demo-generator)** | Turns a script into a narrated video, aligns captions and flags scenes where the voice skipped or changed words. | ElevenLabs · Whisper · FFmpeg |

More experiments → [Lead scoring under data drift](https://github.com/joaofrancowork/lead-scoring-ml) · [A recommender system from scratch](https://github.com/joaofrancowork/recommender-system)

## Two results that changed how I build

- **[Finding the right page is only half the job.](https://github.com/joaofrancowork/rag-docs-assistant#evaluation)** On my small offline test, hybrid search put the correct page first for every answerable question, up from 86% with dense search alone. Answer accuracy stayed at 62% with the extractive generator. I'd work on answer generation next.
- **[A simple baseline can win.](https://github.com/joaofrancowork/llm-finetune-lab#results)** Fine-tuning Qwen2.5-0.5B took accuracy from 15.5% to 90.8% on Banking77. TF-IDF with logistic regression reached 91.0%. For a fixed set of labels, I'd start with the cheaper classifier.

## My toolkit

- **AI engineering** · Claude and OpenAI APIs, RAG, MCP, tool calling, prompt evaluation and LoRA
- **Backend & ML** · Python, TypeScript, FastAPI, Supabase, PyTorch, scikit-learn, Docker and GitHub Actions
- **Product & voice** · Figma, Framer, ElevenLabs, Whisper and FFmpeg

I use AI coding tools including Claude Code and Codex. Dispatch Lab was built with Codex, with the test cases, evaluation code and predictions published alongside it. The public demos use fictional or public data.

**Open to AI Engineer roles in Europe.** [Get in touch](mailto:joaofrancowork@gmail.com) · [See my design work](https://joaofranco.framer.website)

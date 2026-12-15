# João Franco

I build AI assistants for small businesses at [ELEVA](https://www.eleva-ai.pt/), a company I co-founded in Lisbon. I started out in design, including work for Rock in Rio Lisboa. These days I spend a lot of time on what happens between a customer's message and the next action a system takes.

Take a patient asking to move an appointment. Finding a free slot is easy. The part I care about is keeping their original booking intact if they change their mind halfway through.

[Email](mailto:joaofrancowork@gmail.com) · [Design portfolio](https://joaofranco.framer.website) · Open to AI engineering roles in Europe

## Dispatch

[Open the inspector](https://joaofrancowork.github.io/dispatch-lab/) · [Change the review threshold](https://joaofrancowork.github.io/dispatch-lab/#evaluation) · [Read the code](https://github.com/joaofrancowork/dispatch-lab)

A leak in the garage needs a plumber. A broken garage gate goes to access control. What should happen when a resident reports both in one message?

Dispatch lets you inspect the evidence behind each decision. On 32 synthetic requests in Portuguese and English, adding a review rule eliminated 11 wrong assignments at the cost of sending six valid requests to a person. You can replay every one of them.

[The lift that E5 found](https://github.com/joaofrancowork/dispatch-lab/blob/main/retrieval-notes.md) · Multilingual E5 got all 22 routable requests right. With 12 review slots, character trigrams still made two more correct decisions overall. [Full experiment](https://github.com/joaofrancowork/dispatch-lab/actions/runs/49610932353).

## Engineering notes

| Question | Finding |
| --- | --- |
| [When is fine-tuning worth it?](https://github.com/joaofrancowork/llm-finetune-lab#results) | On 3,080 Banking77 messages, LoRA took Qwen from 15.5% to 90.8% accuracy. A TF-IDF classifier scored 91.0%. For these fixed labels I'd start with the simpler model. |
| [What happens after retrieval?](https://github.com/joaofrancowork/rag-docs-assistant#evaluation) | Hybrid search found the right page first for every answerable question in a small test. The extractive answer score stayed at 62%. That points to the next experiment. |
| [Does the model hold up over time?](https://github.com/joaofrancowork/lead-scoring-ml) | A random split gave a sales model 0.81 ROC-AUC. Testing on later contacts brought it down to 0.56–0.59. |

## Tools from my work at ELEVA

- [Sales assistant](https://github.com/joaofrancowork/multi-agent-sales-assistant) — Three Claude agents research, qualify and draft. A person decides whether to send. The public demo runs offline with fictional leads.
- [Voice demos](https://github.com/joaofrancowork/voice-demo-generator) — Whisper checks the narration against the script and aligns captions. [Watch a sample](https://github.com/joaofrancowork/voice-demo-generator/raw/main/docs/demo.gif).
- [MCP tools](https://github.com/joaofrancowork/mcp-server-toolkit) — A TypeScript server with read-only data tools and tests for untrusted input.

I use Claude Code and Codex. The public examples use synthetic or public data. Client code stays private.

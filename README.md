### Hi, I'm João

**AI Product Engineer** · Co-founder of [ELEVA](https://www.eleva-ai.pt) · Portugal

Product designer turned AI engineer: six years designing digital products and campaigns for brands such as
Continente, MEO and Rock in Rio, now building LLM systems for small businesses.
I take an AI feature from the customer's problem to a designed, tested and shipped system, and I care
about what happens after the demo: evals, guardrails, cost, latency and the person on the other side
of the conversation. Design portfolio: [joaofranco.framer.website](https://joaofranco.framer.website)

### What I do at ELEVA

ELEVA is a two-person company in Portugal that automates how small businesses (clinics, services,
trades) handle bookings, enquiries and follow-up. Our client code lives in the private
[eleva-pt](https://github.com/eleva-pt) organisation, so it does not show up on this profile.

- **AI assistants for clinics** on website chat, WhatsApp and phone. I design the conversations and
  the persona, write and version the prompts, and test each release before it reaches a client. My
  co-founder runs the infrastructure (n8n, Supabase, Twilio, ElevenLabs).
- **Prospecting pipeline** on the Claude API: researched and scored 199 Portuguese SMEs across
  6+ sectors and drafted personalised outreach, with a person approving every email.
- **Personalised demo videos**: one narrated demo per prospect, built with TTS, Whisper and ffmpeg.

### About these repositories

These are open-source, standalone versions of problems I met at ELEVA, rebuilt so anyone can read
and run them without client data. I published them in November 2026, which is why they all start
on the same day.

**How they were built.** I work with AI coding agents (Claude Code) as a pair programmer: I choose
the problem, the architecture and the evaluation, the agent writes much of the code, and I review,
run and measure it. Short gaps between commits come from that workflow. The numbers in each README
come from real runs (the LoRA fine-tune trained on my laptop in 12 minutes), and each repo has
open issues for what comes next.

| Project | Where it comes from | What it shows |
|---|---|---|
| [multi-agent-sales-assistant](https://github.com/joaofrancowork/multi-agent-sales-assistant) | ELEVA prospecting pipeline | Three Claude agents with typed hand-offs, a small tool-use runtime, guardrails in code, traces, prompt caching, evals against labels |
| [rag-docs-assistant](https://github.com/joaofrancowork/rag-docs-assistant) | Answering from a client's own documents | Hybrid BM25 + dense retrieval, reranking, cited answers, eval harness in CI |
| [voice-demo-generator](https://github.com/joaofrancowork/voice-demo-generator) | ELEVA demo videos | YAML script to narrated video, Whisper-aligned captions, automatic check that the voice said the script |
| [mcp-server-toolkit](https://github.com/joaofrancowork/mcp-server-toolkit) | Giving agents data safely | TypeScript MCP server with read-only, sandboxed tools, tested against prompt-injection-driven attacks |
| [llm-finetune-lab](https://github.com/joaofrancowork/llm-finetune-lab) | Routing incoming messages by intent | LoRA on Qwen2.5-0.5B: 15.5% to 90.8%, and a TF-IDF baseline that ties at 91.0% |
| [lead-scoring-ml](https://github.com/joaofrancowork/lead-scoring-ml) | Which leads to call first | A random split says ROC-AUC 0.81, the future says 0.56–0.59; calibration and drift monitoring |
| [recommender-system](https://github.com/joaofrancowork/recommender-system) | Study project | Implicit ALS from scratch, temporal evaluation, a hybrid for cold start |

### How I work

- **Measure before and after.** Every LLM feature gets an eval set and a baseline, and sometimes
  the baseline wins.
- **Simple until proven otherwise.** Workflows in code first; agents only where judgement is needed.
- **Guardrails in code**, and a person in the loop where a mistake is expensive.
- **Privacy by design.** EU hosting and data minimisation, especially with health data.

**Tools I use day to day:** Claude and OpenAI APIs, MCP, Claude Code, Python, TypeScript, FastAPI,
PyTorch, scikit-learn, Docker, GitHub Actions, Supabase, Cloudflare, n8n, ElevenLabs, Whisper, Figma,
Framer.

Open to AI Product Engineer, Design Engineer (AI) and Forward Deployed roles in Europe ·
[eleva-ai.pt](https://www.eleva-ai.pt)

# AI service prices

The only place with AI prices. Decision guides and cards link here instead of repeating numbers. All prices are USD, **checked 2026-11-25** against the official pages linked under each table. Check again before a decision: prices change every few months. When a price changes, update the date and the row here, not the guides.

## Models for answers (per 1M tokens, input / output)

| Provider | Model | Standard | Batch | Note |
|---|---|---|---|---|
| Anthropic | Claude Haiku 5.5 | $0.10 / $0.50 | $0.05 / $0.25 | For prompts up to 100K tokens; above that $0.50 / $2.50; prompt cache read $0.01 |
| Anthropic | Claude Sonnet 5.5 | $2 / $10 | −50 % | |
| Anthropic | Claude Opus 5.5 | $4 / $20 | −50 % | |
| OpenAI | gpt-5-mini | $0.25 / $2.00 | about −50 % | Cached input $0.025 |
| OpenAI | gpt-5-nano | $0.05 / $0.40 | about −50 % | |
| Google, Vertex AI / Agent Platform | Gemini 3.6 Flash (same for 3.7 and 3.8 Flash) | $1.50 / $7.50 | $0.75 / $3.75 | **Introductory price until 2026-12-31: $0.75 / $3.75** (batch $0.375 / $1.875) |
| Google, Vertex AI | Gemini 3.5 Flash | $1.50 / $9.00 | $0.75 / $4.50 | |
| Google, Vertex AI | Gemini 3.5 Flash-Lite | $0.30 / $2.50 | $0.15 / $1.25 | |
| Google, Vertex AI and Gemini API | Gemini 3.1 Flash-Lite | $0.25 / $1.50 | $0.125 / $0.75 | |
| Google, Vertex AI and Gemini API | Gemini 3.1 Pro (preview) | $2 / $12 | $1 / $6 | Prompts above 200K tokens: $4 / $18 |
| Cloudflare Workers AI | gpt-oss-120b | $0.35 / $0.75 | — | 10,000 neurons per day free, then $0.011 per 1,000 neurons (Workers Paid plan from $5/month) |

Gemini API (AI Studio): on the free tier your content is used to improve Google products; on the paid tier it is not. Customer data goes only to a paid tier or to Vertex AI (see "Provider access" in [ai-guides](ai-guides.md)).

Sources: [Anthropic](https://platform.claude.com/docs/en/about-claude/pricing), [OpenAI](https://developers.openai.com/api/docs/pricing), [Gemini API](https://ai.google.dev/gemini-api/docs/pricing), [Vertex AI](https://cloud.google.com/vertex-ai/generative-ai/pricing), [Workers AI](https://developers.cloudflare.com/workers-ai/platform/pricing/).

## Embeddings (per 1M tokens)

| Provider | Model | Price |
|---|---|---|
| OpenAI | text-embedding-3-small / -3-large | $0.02 / $0.13 |
| Google | gemini-embedding-2 | $0.20 (batch $0.10) |
| Cloudflare Workers AI | embeddinggemma-2 / bge-m3 | $0.0017 / $0.012 |

Anthropic has no embedding model of its own: use OpenAI, Google, Voyage or Workers AI.

## Not priced here yet

Speech-to-text (D55) and per-page vision costs (D51): take the price from the provider's official page and add a row with the check date before a decision. A page image costs input tokens at the model's normal price.

## Managed RAG and search

| Service | Free per month | Price after that | Also paid |
|---|---|---|---|
| Cloudflare AI Search | 1,000 semantic queries, 1,000 full-text queries, 5M ingestion tokens, 10 GB | $0.75 per 1,000 semantic or hybrid queries, $0.10 per 1,000 full-text, ingestion $0.75 per 1M tokens, storage $2.00 per GB-month, images and OCR +$0.50 per 1M ingestion tokens | The model that writes the answer; Workers AI embeddings and reranking are included; **billing starts 2026-12-01** (the changelog of 2026-10-01 says 2026-11-01; the pricing page, updated 2026-11-17, says 2026-12-01) |
| Google Agent Search (formerly Vertex AI Search), Standard | 10,000 queries (trial), 10 GiB | $1.50 per 1,000 queries | Storage about $5 per GB per month above the free amount |
| Google Agent Search, Enterprise (search + short generated answer) | 10,000 queries, 10 GiB | $4.00 per 1,000 queries | Advanced generative answers (AI Mode) +$4 per 1,000 |
| Google RAG Engine | — | The engine itself is free | Embeddings, model, parser and the vector database; the managed database is Spanner (from 100 processing units), billed per hour even without queries: from about $66 per month |
| Own RAG on pgvector | — | Database already paid, or Neon / Supabase free tier; Neon Launch about $15, Supabase Pro $25 | Embeddings (cents) + the answer model + development time |

Example (about 200 documents): 6,000 questions per month — AI Search about $4 + model, Agent Search Enterprise $0, RAG Engine from about $66, own RAG with Claude Haiku 5.5 about $2; 30,000 questions — about $22 + model, about $80, from about $66, about $9. Below about 10,000 questions a month a managed service is cheaper and faster to start; above it, own RAG is cheaper.

Sources: [Cloudflare AI Search](https://developers.cloudflare.com/ai-search/platform/limits-pricing), [Google Agent Search](https://cloud.google.com/generative-ai-app-builder/pricing), [RAG Engine billing](https://cloud.google.com/vertex-ai/generative-ai/docs/rag-engine/rag-engine-billing).

## How to estimate the cost of a feature

1. Tokens per call: system prompt + history + retrieved chunks + tool descriptions + answer; for an agent, multiply by the number of turns.
2. Cost per call = input tokens × input price + output tokens × output price (a long identical prompt start is cheaper with prompt caching).
3. Per month = cost per call × calls per day × 30; compute now and at ×10.
4. Example: 1,000 order requests at about 3,000 / 300 tokens cost about $7 on Gemini 3.6 Flash at the standard price, about $1.3 on gpt-oss-120b, about $0.45 on Claude Haiku 5.5.

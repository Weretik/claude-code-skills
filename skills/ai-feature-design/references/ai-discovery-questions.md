# AI Discovery Questions

Questions to ask the business before designing an AI feature. They extend section 8 of the architecture discovery bank (Q29–Q32) and use the same rules: pick the questions that apply, ask in plain business language, write why each matters and what you assume if nobody answers. Answers feed the design step: [ai-guides](ai-guides.md), the AI section of the design doc, and the [AI feature card](ai-feature-card.md).

## 1. Is a model needed at all ★

| # | Question | Why it matters | Assume if no answer |
|---|---|---|---|
| ★ AQ1 | What exactly should the assistant do, in one sentence? Show three real examples of the input and the expected result. | Defines the task and the first eval cases | Nothing: without examples the feature is not ready to design |
| ★ AQ2 | Is the request always the same (a button), or written in free words? | Same request → plain endpoint, no model | Free words |
| AQ3 | Is the answer in documents (rules, contracts, help) or in tables (stock, orders, customers)? | Documents → RAG; tables → tool calling | Tables |

## 2. Cost of a mistake ★

| # | Question | Why it matters | Assume if no answer |
|---|---|---|---|
| ★ AQ4 | What happens if the answer is wrong? Who notices, and what does it cost? | Decides draft + confirmation vs automatic | Draft + confirmation by a person |
| ★ AQ5 | Which actions may it only prepare, and who confirms them? (orders, prices, messages to customers, payments) | Write tools only create drafts | Everything that changes data or leaves the company is confirmed |
| AQ6 | Must it ask when data is missing (no customer, several similar items), or may it pick the most likely? | Clarifying questions vs guessing | It asks |

## 3. Data and access ★

| # | Question | Why it matters | Assume if no answer |
|---|---|---|---|
| ★ AQ7 | Who will use it, and must each person see only their own data? | Permissions in tools and in search | Same permissions as in the admin app |
| AQ8 | What data would go to the model provider? May it leave the country or the company? Any personal data? | Provider, region, masking | Paid tier or enterprise platform, no training on data, personal data masked |
| AQ9 | Which documents or tables are the sources, who owns them, and how often do they change? | Index refresh, ownership | Changes daily, refreshed on change |

## 4. Where people use it

| # | Question | Why it matters | Assume if no answer |
|---|---|---|---|
| AQ10 | Where should people use it: inside our app, or from their own ChatGPT or Claude? | In-app tool calling vs an MCP connector | Inside our app |
| AQ11 | Does it answer a person who waits, or process many items in the background? | Streaming vs background job | A person waits → streaming |
| AQ12 | Is it a single question, a conversation, or a task with several steps? | One call, chat history, workflow or agent | Single question |

## 5. Numbers

| # | Question | Why it matters | Assume if no answer |
|---|---|---|---|
| ★ AQ13 | How many requests per day now and in a year? At the peak? | Cost per month, rate limits | Ask: no default |
| AQ14 | How long may a person wait for the answer? | P95 target, model choice, streaming | First words within 2 s, full answer within 15 s |
| ★ AQ15 | What monthly budget for the model is acceptable? Who pays (company API key or each user's own subscription)? | Model choice, limits, alerts | Ask: no default |
| AQ16 | How will we know answers are good enough? Who provides 20–30 real examples and checks them? | Eval set and threshold | The requester provides examples |

## Output

Same format as the architecture discovery bank: one sentence of understanding, the chosen questions with "why" and "if no answer, we assume", and the decisions the requester must make (cost of mistakes, data leaving the company, budget).

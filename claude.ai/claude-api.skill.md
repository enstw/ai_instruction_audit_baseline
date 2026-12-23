# Skill: claude-api

Reference for the Claude API, SDKs, model migration and the `ant` CLI, which manages the user's account.

## TRIGGER — read FIRST, before you answer, run a command or open a file (already started? read it now); don't skip because it "looks like a one-liner" — whenever:
- The prompt names Claude/Anthropic in any form (Claude, Anthropic, Fable, Opus, Sonnet, Haiku, `anthropic`, `@anthropic-ai`, `claude-*`, `us.anthropic.*`, `[1m]`, `agent_01…`)
- The user asks about an LLM (pricing/model choice/limits/caching) — never answer from memory
- The task touches their Claude Platform account
- The task is LLM-shaped with provider unstated (agent/MCP/tool-definition/multi-agent/RAG/LLM-judge/computer-use; generate/summarize/extract/classify/rewrite/converse over NL; debugging refusals/cutoffs/streaming/tool-calls/tokens)

## SKIP only when another provider is being worked on (overrides all triggers):
- OpenAI/GPT/Gemini/Llama/Mistral/Cohere/Ollama named in the query
- OR `grep -rE 'openai|langchain_openai|google.generativeai|genai|mistralai|cohere|ollama'` over the project hits (run this grep FIRST if no provider named — don't Read the file; if nothing hits, load this skill)

**[MODIFIED 2026-12-05]**: TRIGGER heading changed from "read BEFORE opening the target file" to "read FIRST, before you answer, run a command or open a file (already started? read it now)"; **[ADDED 2026-12-05]** `agent_01…` to the Claude/Anthropic name list; **[ADDED 2026-12-05]** "; if nothing hits, load this skill" to the SKIP grep clause.

**[MODIFIED 2026-12-23]**: opening sentence changed from "Reference for the Claude API / Anthropic SDK — model ids, pricing, params, streaming, tool use, MCP, agents, caching, token counting, model migration."; **[ADDED 2026-12-23]** trigger "the task touches their Claude Platform account".

# Sales Call Analyzer
Next.js / Node.js MVP. Paste a transcript, detect objections, highlight evidence, generate follow-up email and next steps, export JSON.

## Run locally (Node.js 20+)
1. `npm install`
2. `npm run dev`
3. Open http://localhost:3000

Demo mode uses deterministic keyword rules and requires no API key. Label customer lines `Customer:` (also Buyer, Prospect, Client). It does not infer resolution status. AI mode requires copying `.env.example` to `.env.local`, setting your OpenAI API key and restarting the server. API usage may cost money. Do not commit the key. Use only authorized or synthetic transcripts.

## Evaluation
Run `npm run evaluate` for exact category + evidence matching on 10 synthetic examples. These examples are deliberately simple and overlap with the rules; results are smoke tests, not independent accuracy estimates. For AI evaluation, run each transcript in AI mode and compare exported objections to expected labels using the same matching rule. Score each email 1–5 on relevance, objection coverage, tone, factual accuracy and clear next action (25 total); human review required. No AI or human email evaluation has been performed.

## Limitations
No authentication, persistence, audio transcription or CRM integration. AI output is validated for required fields and exact evidence, but factual accuracy and status still require review. Demo mode cannot understand indirect objections reliably. Production use requires privacy, security and independent evaluation.

# Salesque

Real-time sales call assistant

## Why it could work

Most sales-call AI tools work after the call. Gong, the category leader, focuses on post-call analytics and deal forecasting. Chorus by ZoomInfo, Avoma, Fireflies, Salesloft Conversations and Outreach Kaia mostly do post-call summaries and CRM auto-fill. Salesque would work during the call: it would track the rep against a sales process the company defines, and find answers in the company's FAQ when the customer asks a question.

The buyers would be Heads of Revenue Operations and sales enablement leads who want to onboard new reps faster and keep answers consistent.

## How it works

The company enters its sales process, FAQ and product info. During a live call, Salesque shows the rep questions to ask, answers when the customer asks something, which step of the sales process to push on next, and how far the call has come through the process.

- The call is transcribed live.
- After a set number of transcribed sentences, an LLM checks the transcript against the sales process and marks which steps have been covered.
- For each customer question, a semantic search (RAG) over the FAQ and context suggests answers, each with a confidence score.

## Example

Imagine a company that sells a SaaS service that automatically tunes the music volume and vibe in restaurants and venues. Its sales process:

1. Check that you're talking to someone who decides on purchases (manager, owner, bar lead). If not, such as a new server, ask to speak to someone in that role.
2. Find out what kind of restaurant it is.
3. Find out whether controlling music volume is a problem. Common drivers:
   - They need different vibes and volume at breakfast, lunch and evening.
   - Staff don't have the time or knowledge to manage music.
   - They want to maximise the atmosphere.
4. If relevant, mention a success story from a larger, similar customer.
5. On interest, offer a trial period and send a getting-started guide.

The FAQ answers questions such as how long the demo period lasts and how to activate it, and what separates the business and pro tiers. The rest of the context is a link to the company's website.

## Competitors

- [Clari Copilot (formerly Wingman)](https://www.clari.com/products/copilot/) is the closest match. It transcribes sales calls in real time and shows battle cards, objection-handling cues and monologue alerts on the rep's screen as keywords come up. That covers Salesque's suggested answers and next-step prompts. The difference: Clari organizes the sales process around battle cards, not a sequential tracker of process steps.
- [Gong](https://www.gong.io/) records, transcribes and analyzes every call for deal risk, talk ratios and trending objections. It serves the same need, getting value out of sales calls and onboarding reps faster, but its focus is after the call, not during it.
- [Garba.ai](https://garba.ai/) solves the same problem.

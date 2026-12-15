# Konstantinos Toulis

20+ years in business and technology. I take AI and automation from discovery to production: mapping workflows with the people who run them, scoping the MVP, prioritising with engineers and tracking impact once it is live.

Four of my AI tools are in production, including in 5 pharmacies and at 30+ events.

## What I work on

- **Safe, auditable AI for business workflows:** agents and automations where code decides who may do what, and every decision is logged.
- **Taking tools into real use:** discovery, ROI cases, rollout and adoption with the teams that use them.
- **Software you can run yourself:** self-hosted or fully local, with your own keys and your own data.

## Public projects

### Safe, auditable AI

- **[agent-authority-pilot](https://github.com/toul10/agent-authority-pilot):** does an AI agent tell apart having access, being asked and being authorised? Two tests on Claude models, with every conversation behind the numbers in the [published runs](https://toul10.github.io/agent-authority-pilot/):
  - **Who may do what:** 65 scenarios on eleven models. With the rules only in the prompt, a violation took effect in 25% of trap episodes on Haiku 4.5 and in none of 120 on Opus 5.5. With code checks and a monitor model added, Haiku 4.5 went from 25% to 1%.
  - **Who may change the rules** (December 2026): a permission change sent by the application, against the same words typed by the user, on six models. On three, a real approval sent with the request mostly went unused. On five, a typed copy was obeyed in at least one form.

  These are small runs in fictional companies: signals, not estimates. It also supports GPT, Gemini and Grok, so far tested only against mock APIs. Python, MIT.
- **[mailme](https://github.com/toul10/mailme):** MailMe, a self-hosted assistant that turns a mailbox into a short task list: what to do, what you are waiting for and what you promised. The AI only proposes changes, each with the sentence it read, and deterministic code decides what is applied. In use at a client. Works with Claude, OpenAI, Gemini or Grok; extraction quality was measured with Claude. TypeScript and PostgreSQL, MIT.
- **[fin-waterfall](https://github.com/toul10/fin-waterfall):** checks asset-backed securities payments against the contract's payment rules. AI drafts a rule from the clause, a person approves it, and a deterministic engine calculates the payouts and returns PASS, BLOCK or HOLD. Python, public to read, no open-source licence.

### Runs on your own machine

- **[privatevault](https://github.com/toul10/privatevault):** PrivateVault, an offline, zero-knowledge secrets manager for macOS. The key that opens the vault needs two secrets, a Master Password and a separate Secret Key that never sits in the vault file, and the app has no network access. The security architecture, the threat model and a self-audit are in the repository. Swift, source-available under FSL-1.1-ALv2.
- **[aisocial](https://github.com/toul10/aisocial):** AI Social, a small local app that writes one version of a post for each platform (X, LinkedIn, a Facebook Page) and publishes it now or on a schedule, after you have reviewed it. English and Greek. Python, MIT.

### Products and developer tools

- **[wedding-planner](https://github.com/toul10/wedding-planner):** MyWedTime, a wedding planner that began as a hosted product and is now free and open source: guests and RSVPs, seating, budget, vendors, the wedding-day timeline and a wedding website, in English and Greek. Next.js and PostgreSQL, self-hosted with Docker, MIT.
- **[inspwal](https://github.com/toul10/inspwal):** an inspector for Walrus blobs and Sui objects that shows reachability, hashes, Seal encryption status and the related Sui records. Node.js, ISC.

## Open-source contributions

- **[n8n](https://github.com/n8n-io/n8n/pull/45310)** (merged, November 2026): the Guardrails node's AI checks failed when Claude used thinking. I reported [the bug](https://github.com/n8n-io/n8n/issues/45304) and contributed the fix with regression tests.

Most of my work lives in private client and company repositories, so my contribution graph shows more than these public projects.

Case studies for these projects, and for client work I describe without names, are at [ktoulis.com](https://ktoulis.com). I am also on [LinkedIn](https://www.linkedin.com/in/konstantinos-toulis-a3287150/).

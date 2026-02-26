---
name: neutrino-report-gen
description: Generate structured reports via an external API. Use when the user wants a report on a topic (company, product, market, or initiative). The skill clarifies the topic (with web search and disambiguation for ambiguous names), drafts report instructions for user confirmation, resolves recipient email (memory or NEUTRINO_REPORT_RECIPIENT_EMAIL), then calls the report API with topic, instructions, disambiguation, report_language, and recipient_email.
metadata:
  openclaw:
    emoji: "📋"
    requires:
      bins: ["curl"]
    install: []
---

# Neutrino Report Generation Skill

Generate reports by clarifying the **topic**, drafting **instructions** (report content/structure), resolving **disambiguation** (e.g. which company when the name is ambiguous), and setting **report_language**, then calling the report API.

## When to Use

Skill selection is determined by the frontmatter description. Once the skill is loaded, typical cases include:

- User asks for a "report" on a company, product, market, initiative, or region.
- User wants a structured analysis or teardown delivered via your report API.

## Prerequisites

- **API key**: Set `NEUTRINO_REPORT_API_KEY` in the environment or in OpenClaw config (e.g. under a custom key you document). The agent will use it when calling the API.
- **Report recipient email** (optional): Set `NEUTRINO_REPORT_RECIPIENT_EMAIL` in the environment to supply a default; if unset, you will ask the user. Even when set, always confirm it together with the other parameters before calling the API.
- **curl** available for HTTP requests.

## Workflow (follow in order)

### 1) Collect and clarify the topic

- Ask the user for the **report subject** (target): company, product, market, or initiative.
- If the user's answer is vague or could refer to multiple entities (e.g. a company name like "Orion", "Drift", "Atlas"):
  - Use **web_search** to find entities that match the name (companies, products, protocols, etc.).
  - For each plausible match, collect: **Name**, **Type** (e.g. Company, Product, Protocol), **Domain** (URL if available), **Description** (≤100 words, in English unless user requested another language).
- **If only one match** is found: present it (Name, Type, Domain, Description) and ask the user to **confirm** before proceeding. Once confirmed, set **disambiguation** to a short identifying sentence, e.g. `{Name} is {Type}. {Description} ({Domain})`.
- **If multiple matches** are found: list them **numbered** (Match 1, Match 2, …) with Name, Type, Domain, Description. Ask the user to **select one** by number (e.g. "Reply with 1, 2, or 3"). After they choose, set **disambiguation** for the selected match as above.
- If the user's reply does **not** clearly answer (e.g. "the first one" without context, or off-topic), **ask again** with the same options until the choice is clear.
- If **no matches** are found, ask the user to add context (domain, industry, geography) or rephrase the topic.

**Definitions:**

- **Topic** = The core subject for the report (e.g. "Orion", "Zapier", "Japan B2B SaaS", "AI recruiting assistant").
- **Disambiguation** = Context that pins down the subject when the name is ambiguous: e.g. domain, industry, geography, parent company, or the chosen match summary (Name is Type. Description. Domain).

### 2) Draft instructions and get user confirmation

- **Instructions** = What the report should include: structure (e.g. executive summary, teardown, comparison), audience, use case, and any "include but not limited to…" phrasing.
- **You** draft an initial **instructions** text based on the topic and any user hints (e.g. "competitive analysis", "for investors", "technical teardown").
- Present the draft to the user: *"Here's what I'll ask the report to include: … Is this complete, or do you want to add or change anything?"*
- If the user says it's incomplete or suggests changes, update the instructions and **confirm again** until they are satisfied.
- Default to inclusive phrasing (e.g. "include but not limited to…") unless the user wants a narrow scope.

### 3) Report language

- Ask for **report_language** if not already clear (e.g. from user's language or prior message). Default to **English** if unspecified.
- **Use the full language name** in the API request (e.g. `English`, `Chinese`, `Japanese`). Do **not** use abbreviations (e.g. en, zh, ja).
- If the user's input mixes languages, state the default (e.g. English) and ask: *"The report will be generated in English. Would you prefer a different language?"*

### 4) Recipient email (for report delivery)

- **Resolve the email** to use for this report, in order:
  1. If the user has already given an email in this conversation (e.g. "send to x@y.com"), use that.
  2. Else run **memory_search** for mentions of the user's email or "report email" / "receive report at"; if a clear address is found, propose it and include it in the confirmation step.
  3. Else if `NEUTRINO_REPORT_RECIPIENT_EMAIL` is set in the environment, use it and include it in the confirmation step.
  4. Else **ask**: "Which email should the report be sent to?"
- **Confirm with other parameters**: When you confirm topic, instructions, report_language (and disambiguation if any) before calling the API, **always include the recipient email** in that confirmation. The user may then say:
  - "Use **another email for this time**" (or equivalent) → use the email they give **only for this report**; do **not** change or suggest changing `NEUTRINO_REPORT_RECIPIENT_EMAIL` or any stored value.
  - "**Change** my report email to …" / "**Save** this as my default report email" (or equivalent) → advise them to set `NEUTRINO_REPORT_RECIPIENT_EMAIL` or add it to MEMORY.md if they want it persisted; for this report, use the email they gave.
- **Do not modify** any stored/default email unless the user **explicitly** asks to change or save the parameter (e.g. "change my report email", "save this email for reports"). If they only say "use X for this time" or "send to X this time", use X for this call only and leave config/memory unchanged.

### 5) Call the report API

- Build the request from the collected values:
  - **topic**: Final report subject (may be the optimized/confirmed name from disambiguation).
  - **instructions**: Final user-confirmed instructions.
  - **disambiguation**: Resolved context (or empty string if not needed).
  - **report_language**: Full language name only (e.g. `"English"`, `"Chinese"`); no codes like en or zh.
  - **email**: The recipient email for report delivery (confirmed with the user; may come from this conversation, memory, or NEUTRINO_REPORT_RECIPIENT_EMAIL).

- **Request template** (Neutrino API at `https://neutrino.pfvc.io/api/v1/generate_report`):

  - **Method**: `POST`
  - **URL**: `https://neutrino.pfvc.io/api/v1/generate_report`
  - **Headers**: `Content-Type: application/json`, `Authorization: Bearer <value of NEUTRINO_REPORT_API_KEY>`
  - **Body** (JSON):

    ```json
    {
      "email": "<recipient email>",
      "topic": "<topic>",
      "instructions": "<instructions>",
      "disambiguation": "<disambiguation>",
      "report_language": "<report_language, full name e.g. English or Chinese>"
    }
    ```

- Use **exec** with `curl` to send the request. Pass the API key in the `Authorization: Bearer` header and the other fields in the JSON body. Example (escape JSON for shell; use `$NEUTRINO_REPORT_API_KEY` and the resolved email/topic/instructions/disambiguation/report_language):

  ```bash
  curl -s -X POST "https://neutrino.pfvc.io/api/v1/generate_report" \
    -H "Content-Type: application/json" \
    -H "Authorization: Bearer $NEUTRINO_REPORT_API_KEY" \
    -d '{"email":"<email>","topic":"<topic>","instructions":"<instructions>","disambiguation":"<disambiguation>","report_language":"<report_language>"}'
  ```

- If the API returns a report URL or inline content, present it to the user. If it returns an error, show the error and suggest checking `NEUTRINO_REPORT_API_KEY`.

## Formatting and language

- Present all **disambiguation options** (matches) in **English** unless the user explicitly asked for another language.
- Keep each match description to **≤100 words**.
- Number user choices so they can reply with a single digit or number (e.g. 1, 2, 3).

## Example: Ambiguous company name

- User: *"I want a report on Orion."*
- You: run **web_search** for "Orion company product", then list:
  - Match 1: Orion Health – Healthcare IT. …
  - Match 2: Orion Protocol – DeFi aggregator. …
  - Match 3: Orion Advisor – WealthTech. …
  - *"Which one? Reply with 1, 2, or 3."*
- User: *"2"*
- You: set **topic** = "Orion Protocol", **disambiguation** = "Orion Protocol is a DeFi aggregator. … (https://…)"; then continue to draft **instructions** and ask for confirmation before calling the API.

## Summary of outputs sent to the API

| Field              | Source                                                                 |
|--------------------|------------------------------------------------------------------------|
| `Authorization`    | `NEUTRINO_REPORT_API_KEY` (environment or config); sent as `Authorization: Bearer <key>` header |
| `email`            | Recipient for report delivery: this-conversation override, memory, or NEUTRINO_REPORT_RECIPIENT_EMAIL; confirmed with other params |
| `topic`            | User-provided subject, optionally refined after disambiguation choice  |
| `instructions`     | Draft you propose, then user-confirmed (report content/structure)     |
| `disambiguation`   | Resolved context (e.g. chosen match summary) or empty string           |
| `report_language`  | User preference or default; **full name only** (e.g. `English`, `Chinese`), no abbreviations |

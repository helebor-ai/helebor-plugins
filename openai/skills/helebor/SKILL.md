---
name: helebor
description: Work with Helebor, the Expert or Search co-agent that holds a team's information. Use when helebor_* tools are available, or when the person asks about material they have given to Helebor.
---

# Working with Helebor

Helebor holds the person's information and answers from it. First check which Helebor tools you have.

**If `helebor_ask` is present, you are talking to an Expert co-agent.** It knows its subject inside and out and keeps up with new material. Brief it as you would a consultant.

- Start with `helebor_overview` so your briefs use its terms.
- State the outcome you want, not the steps. Put related questions in one brief.
- Follow up by passing back the `conversation` it returned.
- Use `helebor_commission` for large work, such as a comparison across everything or a measure to track, and collect it with `helebor_report`.
- Never settle a disagreement yourself. Show `helebor_disagreements` to the person and record only their decision with `helebor_decide`.

**If `helebor_search` is present, you are talking to a Search co-agent.** It returns ranked results. Send narrow queries that name the thing you are looking for, several small ones rather than one broad one. When a result carries `answer`, use it.

**In both cases**

- Do not grep or re-read the source documents yourself. Helebor has read them.
- Quote the sources it returns, with the document name.
- Hand over new material with `helebor_hand_over` (text) or `helebor_request_upload` (files), and check `helebor_status` before relying on it.

**Example.** Asked whether berth fees at the north harbour rose after the 2031 tariff notice, send one brief: "Berth fees at the north harbour before and after the 2031 tariff notice, by vessel class, with the notice's effective date." Then quote the sentences it cites.

# Audit your tech stack

> **How you'll submit this lab**
>
> This repo is your lab. Fork it, do the work described below in your fork, then open a pull
> request back into this repository. An AI reviewer will check your PR against `rubric.md` and
> leave feedback directly on the PR. See `README.md` for the full workflow.

Investigate the **public sustainability information** for **3-5 tools you actually use** in your AI stack. Use only **official vendor sources** to document what each company clearly says, what it does **not** say, and how that affects greener decisions. This lab practices **honest framing**: no greenwashing, no fake rankings, and no pretending public disclosures answer questions they do not answer.

---

## Overview

**Learning objectives**

- By the end, you can **explain** what public sustainability signals a tool in your stack does or does not publish.
- By the end, you can **evaluate** whether that public information is specific enough to support a greener tooling or deployment decision.

**This lab practices:** reading public sustainability claims critically for the tools you already use.

**You will use concepts from today's lesson:** measurement limits, **SCI-style thinking** about what public data can and cannot tell you, and **claim -> evidence -> unknown** framing.

**Prerequisites:** Complete **[Green Software & Sustainable AI](../content/01_green-tech-fundamentals.md)** and know the main tools in your current project or bootcamp stack.

**In scope:** Official vendor pages, trust centers, infra or hosting docs, data-location docs, sustainability reports, responsibility pages, annual reports, and PDFs published by the vendor.

**Out of scope:** Marketing rankings, blog opinions, exact per-request carbon numbers you cannot verify, and any claim without a source.

---

## Submission hygiene

- **Filenames:** Use clear, descriptive names for Markdown, PDF, or slide exports in the repo.
- **Scope:** Your **GitHub** repository must contain **only materials for this lab**—no unrelated projects or personal dumps.
- **README:** In your GitHub repository, include a `README.md` that maps each file (evidence table, reflection, exports).

**GitHub only:** Submit the URL to a **GitHub repository** with your artifacts committed (for example `research.md`, exported PDF, screenshots)—**not** a standalone Notion or Google Doc link as the sole submission.

## What you will submit

In your **GitHub** repository, include:

1. A **tool evidence table** for **3-5 tools** from your stack.
2. A **short reflection (3-5 sentences)** covering:
   - one tool with the **clearest** public information
   - one tool with the **most important unknown**
   - one **design, hosting, or model-choice** decision you might change on a bootcamp project

**Length:** About **1 page** or **up to 8 slides**.

---

## Kick-off

**Setup**

- Open a browser and a doc or slide deck.
- Make a list of the tools in your current stack.
- If you self-host anything, keep your host or region notes nearby.

**Resources**

- Official docs
- Trust center or security pages
- Sustainability or responsibility pages
- Data center, hosting, or region pages
- Vendor-published PDFs or annual reports

**This lab practices** checking whether public vendor information is useful enough for greener decision-making.

**You will use** the lesson ideas of **measurement limits** and **claim -> evidence -> unknown**.

**First step:** Write down **3-5 tools** you actually use or expect to use in your stack. Examples: **n8n**, **Hostinger**, **OpenAI/GPT**, **Anthropic/Claude**, **LangSmith**, vector databases, hosting providers, monitoring tools, or model platforms.

**Expected output:** A starter table with your chosen tools listed, plus **one completed row** for a single tool using an official source.

**First 10-minute win:** Finish the **Tool**, **What I use it for**, **Evidence URL + access date**, and **Unknown / not disclosed** cells for one tool.

---

## CFU checkpoints

1. **Recognize:** Choose **3-5 tools** from your stack and find **one official source** for each.
2. **Apply:** Complete **one full row** for one tool using **claim -> evidence -> unknown**.
3. **Integrate:** Complete all rows and add a note on which vendors are **more transparent** vs **more vague**.
4. **Verify:** Use the checklist below so every factual statement has a source or clearly says **not found**.
5. **Stretch:** Add one recommendation for how you would choose, configure, or question tools more responsibly in a future project.

### Pre-submit checklist

- [ ] I researched **3-5 tools** I actually use.
- [ ] Every factual row includes an **official URL + access date** or **not found**.
- [ ] I did not treat a slogan like **carbon neutral** or **100% renewable** as enough evidence by itself.
- [ ] I named at least **one important unknown** for each tool.
- [ ] My reflection includes **one concrete decision** I might change.

---

## Core

### Step 1: Pick your stack tools

Choose **3-5 tools** that are actually part of your work. You do not need a perfect stack, but your list should be real enough that a reviewer can understand why each tool matters.

If a tool is **self-hosted**, include the hosting provider or region in your notes. For example, **n8n self-hosted on Hostinger** is a different sustainability story from **n8n Cloud**.

### Step 2: Research public evidence

For each tool, look for public information such as:

- Hosting or data center regions
- Sustainability, climate, or responsibility commitments
- Energy, renewable electricity, water, PUE, or reporting details
- Certifications, audits, or third-party assurance
- Clear limits in what the company does **not** disclose

Use **official vendor pages only** as proof. External blogs can help you search, but they do not count as evidence in the table.

### Step 3: Fill the evidence table

Copy this template into your doc:

| Tool | What I use it for | Deployment note | What the vendor publicly says | Evidence URL + access date | What is unclear or not disclosed | Why this matters for greener decisions |
| ---- | ----------------- | --------------- | ------------------------------ | -------------------------- | -------------------------------- | -------------------------------------- |
| Example: n8n | Workflow automation | Self-hosted on Hostinger EU region | Vendor explains self-host vs cloud and some infra/security details | | Exact per-workflow energy use is not public | Hosting and architecture choices matter more than slogans |
| | | | | | | |
| | | | | | | |
| | | | | | | |
| | | | | | | |

When you see claims like **carbon neutral**, **100% renewable**, or **sustainable infrastructure**, ask:

- What exactly is being claimed?
- Is there a date, scope, or methodology?
- Is the company describing **operations**, **market instruments**, or just a high-level promise?
- What would you still need to measure yourself for your own **R**?

### Step 4: Compare transparency

After your table, add **3-4 sentences** comparing the quality of public information across your tools. Focus on questions like:

- Which vendor gives the most specific evidence?
- Which one stays mostly at the slogan level?
- Which missing detail matters most for a real engineering or consulting decision?

---

## Reinforce

Write one sentence using the lesson vocabulary:

**If my functional unit R is ___, public disclosures help me understand ___, but they do not tell me ___ .**

This keeps the lab tied to the lesson's idea that public sustainability pages are only **one input**, not a full measurement system.

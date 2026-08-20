# AI Tech Stack Sustainability Audit

This repository contains the deliverables for the **LAB | Audit your tech stack** assignment. The goal of this project is to critically investigate the public sustainability information and claims made by vendors of tools actively used in an AI tech stack. 

The focus is on applying honest framing—avoiding greenwashing, identifying clear vendor claims based on official sources, and highlighting critical unknowns that affect greener architectural and deployment decisions.

## Repository Structure

* **`README.md`**: This document, providing an overview of the project and mapping the repository contents.
* **`research.md`**: The core lab submission. It includes:
    * **Tool Evidence Table**: A detailed breakdown of claims, evidence, and unknowns for OpenAI, n8n, Render, and Pinecone.
    * **Transparency Comparison**: An analysis of which vendors provide actionable data versus those lacking environmental disclosures.
    * **Reflection**: Key takeaways regarding the clearest tool, the most important unknown, and actionable changes for future bootcamp projects (e.g., changing deployment regions and implementing aggressive caching).
    * **Reinforcement**: Application of the "functional unit (R)" concept to the audited stack.

## Tools Audited
* **OpenAI (GPT)**: LLM Inference & Generation
* **n8n**: Workflow Automation & Orchestration
* **Render**: Cloud Hosting / PaaS
* **Pinecone**: Serverless Vector Database

## Key Takeaway
Public sustainability disclosures can help guide infrastructure choices (such as explicit region selection on Render), but the severe lack of per-query energy footprints across major AI and database providers (like OpenAI and Pinecone) creates significant blind spots for measuring actual workload emissions.

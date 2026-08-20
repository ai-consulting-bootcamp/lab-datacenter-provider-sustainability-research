# LAB | Audit Your Tech Stack

## Kickoff

### Tools I use frequently
* OpenAI / GPT — LLM/API
* n8n — workflow automation
* Render — hosting your API
* Pinecone — vector database

### Resources
https://render.com/docs/regions "Regions – Render Docs"
https://security.pinecone.io/ "Pinecone Trust Center"
https://academy.openai.com/en/public/clubs/higher-education-05x4z/resources/environmental-impact-of-ai "Environmental Impact of AI - Resource | OpenAI Academy"
https://n8n.io/workflows/14433-orchestrate-sustainability-lifecycle-analytics-with-gpt-4o-slack-gmail-and-google-docs/ "Orchestrate sustainability lifecycle analytics with GPT-4o, Slack, Gmail and Google Docs | n8n workflow template"

## 1. Tool Evidence Table

| Tool | What I use it for  | Deployment note  | What the vendor publicly says  | Evidence URL + access date   | What is unclear / not disclosed   | Why this matters for greener decisions  |
| ----- | --- | ------ | ------ | ----- | ------ | ----- |
| **OpenAI / GPT**  | LLM inference, generation, analysis  | Cloud/API; exact serving infrastructure depends on OpenAI's infrastructure | OpenAI says it is working to reduce energy use across training and inference and to improve hardware/software efficiency. It also says proprietary energy benchmarks for models such as GPT-4 have not been published. OpenAI has additionally described specific infrastructure projects, including Stargate Norway, planned to use entirely renewable power and closed-loop liquid cooling. It states that, "independent analysis by Epoch AI  found that typical ChatGPT queries using GPT-4o likely consume ~0.3 watt-hours—10x less than earlier estimates. That’s roughly equivalent to running a laptop or LED lightbulb for a few minutes." ([OpenAI Academy][3]) | [OpenAI — Environmental Impact of AI](https://academy.openai.com/en/public/clubs/higher-education-05x4z/resources/environmental-impact-of-ai?utm_source=chatgpt.com) — accessed 2026-08-20 | Exact energy/carbon per request for the model I use; model-specific embodied emissions; exact electricity mix for the infrastructure serving my requests; water use per request. Does not publish a public sustainability report. | IWithout API energy usage metrics, downstream developers are totally unable to measure the Scope 3 emissions of their own AI features.  |
| **n8n**   | Workflow automation and orchestration  | Using bootcamp hosted version | Promotes a "Sustainable Use License" (which refers to a fair-code business model, not ecology). Maintains a robust Trust Center for GDPR and data security.  | [n8n Privacy & Security](https://docs.n8n.io/privacy-and-security/sustainable-use-license) — accessed 2026-08-20   | Exact energy per workflow/execution; n8n's own operational carbon footprint; energy/water characteristics of the infrastructure for a particular n8n Cloud deployment.  | Self-hosting gives the user more control over the infrastructure choice. As a result, infrastructure-related environmental impacts depend largely on the selected hosting provider, region, instance size, and workload. n8n's public documentation does not provide enough data to calculate the carbon footprint of my self-hosted workflows.  |
| **Render**   |Hosting and running my API  | API deployed on Render; Oregon - exact region used in the final submission  | Render publicly documents that services and datastores can be deployed in regions including Oregon, Ohio, Virginia, Frankfurt, and Singapore. It also provides autoscaling and lets developers choose regions for regional services. However, I could not find a current official Render sustainability report with workload-level carbon, energy, water, renewable-electricity, or PUE figures. ([Render][1]) | [Render Regions documentation](https://render.com/docs/regions) — accessed **2026-08-20** | Exact energy use or carbon emissions of my API; PUE/WUE; renewable-electricity sourcing for my specific deployment; a customer-facing carbon-footprint estimate.  | Developers cannot get direct carbon metrics from Render; Region and scaling are still engineering choices I can control, but Render's public information does not let me calculate or confidently compare the carbon footprint of my API deployment. |
| **Pinecone** | Vector database for embeddings and similarity search | Managed cloud service; region: us-east-1 | Pinecone documents that indexes run on AWS, Google Cloud, or Azure and requires users to choose a cloud and region when creating an index. Its current public documentation lists, among others, Frankfurt, Ireland, the Netherlands, Virginia, Oregon, Singapore, and Iowa depending on the cloud and plan. Pinecone also documents a BYOC option for supported cloud providers. [Pinecone Trust Center](https://security.pinecone.io/) - accessed **2026-08-20** | Pinecone does not publicly provide a verified energy, carbon, or water figure per vector query, embedding, upsert, or stored vector. The public documentation also does not by itself provide a complete sustainability comparison between its available cloud regions. | High-throughput vector searches require constant compute. Without efficiency metrics, developers have a massive blind spot in measuring the energy cost of their RAG architecture. |


## 2. Transparency Comparison
Across this stack, there is a distinct lack of direct sustainability reporting. Pinecone, Anthropic, OpenAI, and n8n are virtually silent on ecological impact, dedicating their transparency hubs entirely to data security, privacy, and uptime. OpenAI stays mostly at the slogan level, referencing environmental stewardship in job postings but providing no public datasets. Render provides the most actionable technical evidence simply by explicitly documenting its physical deployment regions and underlying providers (AWS/GCP). The missing detail that matters most for a real engineering decision is the per-query energy footprint for both the LLM API and the vector database, as these are the most compute-heavy components of a modern AI stack.

## 3. Reflection
**Clearest Tool:** Render provides the most actionable public information by clearly listing its physical regions and upstream infrastructure providers, which allows me to at least look up the physical grid carbon intensity of my chosen deployment location.

**Most Important Unknown:** Pinecone and OpenAI share the most important unknown; because neither releases energy efficiency data per query/token or technical documentation, it is impossible to calculate the real environmental cost of running my RAG pipeline.

**Decision to Change:** For my bootcamp project, I will change my deployment configuration on Render to explicitly run in a region with a verifiable low-carbon grid (such as Frankfurt, Germany, rather than a fossil-heavy US region) and I will implement aggressive query caching so I do not burn LLM and Pinecone API energy on redundant user prompts. Also, I would reduce unnecessary API and model calls, and avoid overbuilding vector indexes.

Overall, this research showed me that public sustainability disclosures can support better questions and architecture decisions, but they cannot replace workload-level measurement.


## 4. Reinforce
If my functional unit R is one successfully generated answer from my RAG application, public disclosures help me understand the physical data center region where my backend is hosted (via Render), but they do not tell me the actual compute energy used by Pinecone and OpenAI to retrieve the context and generate that answer.
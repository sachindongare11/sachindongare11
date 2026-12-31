[![Sachin Dongare · Applied AI Engineer](./assets/profile.svg)](https://github.com/sachindongare11/aml-graph-investigator/blob/main/docs/worked_investigations.md "Explore the transaction pattern in the first case study")

I started in data engineering. Today I build **AI agents and retrieval systems** for financial services. I test them against simple baselines and publish the results, including the cases where the baseline wins.

[LinkedIn](https://www.linkedin.com/in/sachindongare1311/) · [Substack](https://reinforcementlearner.substack.com/) · [Email](mailto:sachindongare1311@gmail.com)

## What a valid citation can hide

I built [**AML Graph Investigator**](https://github.com/sachindongare11/aml-graph-investigator) to flag suspicious accounts using LightGBM and a Neo4j graph of five million synthetic transfers. Then I gave a read-only LLM agent and a rules-based investigator the same 200 alerts.

The agent completed 195 reports. **All 1,548 transaction IDs it cited were valid**, yet 38 of the 411 amounts it quoted didn’t match the database. Only 79 reports were free of unsupported or contradictory claims.

The rules-based investigator made the right call on **eight more alerts**. I counted a decision as correct only if it escalated a genuine case or closed a false alarm.

[Read the evaluation](https://github.com/sachindongare11/aml-graph-investigator/blob/main/eval/results/20261026T131544.md) · [Explore three cases](https://github.com/sachindongare11/aml-graph-investigator/blob/main/docs/worked_investigations.md)

## More projects

### [FCA Handbook Q&A](https://github.com/sachindongare11/fca-reg-assistant)

I [compared three retrieval methods](https://github.com/sachindongare11/fca-reg-assistant/blob/main/eval/results/20261025_170130.md) for a RAG assistant that cites individual provisions in the UK Financial Conduct Authority’s Handbook. On a draft question set, recall@5 rose from **0.637** with vector search to **0.806** with hybrid search and reranking.

### [RegDesk](https://github.com/sachindongare11/RegDesk)

This [LangGraph agent](https://github.com/sachindongare11/RegDesk/blob/main/services/agent-api/app/graph.py) answers questions about Irish and EU financial regulations. It searches Qdrant through MCP and checks citations against the passages it retrieves. I deployed it on Azure Kubernetes Service with Terraform and Argo CD.

### [Transcription pipeline](https://github.com/sachindongare11/transcription-pipeline)

I built a Python service that runs Whisper locally through FastAPI or the command line. On a 510-word synthetic recording, [splitting audio at pauses](https://github.com/sachindongare11/transcription-pipeline#5-results) lowered the word error rate from **5.29% to 1.96%** compared with fixed 20-second cuts.

---

I’m open to collaborating on **public-interest machine learning**, especially projects using weather or climate data. [Get in touch](mailto:sachindongare1311@gmail.com).

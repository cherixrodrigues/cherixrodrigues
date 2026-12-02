# Francisco Rodrigues

**AI Developer** · MSc Computer Science & Engineering @ UTAD · Porto, Portugal

I like taking an AI idea from a notebook to something people can actually use, and measuring honestly whether it works.

---

## What I build

- **LLM agents** that call tools, plan in several steps and keep a human in the loop for anything that matters
- **RAG systems** that answer from real business knowledge, with permissions and sources
- **ML models evaluated on data they never saw**, with the failed experiments documented, not hidden
- **The product around the model**: API, interface and deployment, so the AI doesn't stay in a notebook

## Currently

- **AI Developer @ Grupo L&F**: AI assistant inside a production platform for insurance, finance and real estate (LLMs, RAG, tool integration, agentic workflows)
- **MSc @ UTAD**: Machine Learning, Distributed Systems, Systems Integration, Information Security
- **Building**: new AI projects for this profile. More coming soon.

---

## Projects

### [Recruitment Decision Agent](https://github.com/cherixrodrigues/soccersolver-decision-agent)
`Python` `LLMs` `MILP` `scikit-learn` `FastAPI` `MCP`

An AI agent for football recruitment. A sporting director writes *"a left back under 3M€ who fits LaLiga"*.

- The LLM turns the request into an optimisation problem; **it never picks the player**. A MILP over real Transfermarkt data does.
- **62% successful signings vs 51%** for the best simple rule, on seasons the model never saw
- Tool-calling loop that finds the smallest change when a search is impossible
- Every tool exposed over **MCP**, usable from Claude Desktop or Claude Code
- Two earlier test scores were thrown out (a look-ahead leak and non-deterministic training), and the README explains why

### [RP-CNN](https://github.com/cherixrodrigues/RP-CNN-Classification)
`Python` `PyTorch` `ResNet-50` `Transfer Learning`

Deep learning classifier for Retinitis Pigmentosa genes from medical images.

- Transfer learning with layer-wise fine-tuning across 5 gene groups
- Validated with 5-fold cross-validation
- Results proposed by my professor for a scientific paper

### [Votium](https://github.com/FranciscoLopes8/Votium)
`Solidity` `React Native` `Node.js` `MongoDB`

Decentralised e-voting platform, built as a team.

- Ballots stored on-chain with double-vote prevention
- Cross-platform mobile app and a REST API secured with JWT and OTP
- Stress-tested on a Raspberry Pi 3 with 1 GB of RAM

---

## Stack

| | |
|---|---|
| **AI / ML** | Python · PyTorch · scikit-learn · LangGraph · LangChain · RAG · MCP |
| **Backend** | FastAPI · Node.js · Express · C# / ASP.NET |
| **Frontend** | TypeScript · React · React Native |
| **Data & infra** | SQL Server · MongoDB · Firestore · Chroma · Docker · Kafka · RabbitMQ |

---

[LinkedIn](https://www.linkedin.com/in/franciscorodrigues-dev) · Open to AI/ML roles in the Porto area

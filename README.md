<div align="center">

# Komal Vardhan Lolugu

**AI Architect · Independent Researcher**

Agent protocols · Agent evals and reliability · Voice AI for Indian languages

<a href="https://komalvardhan.com"><img src="https://img.shields.io/badge/Website-komalvardhan.com-111111?style=flat-square" alt="Website"/></a>
<a href="https://www.linkedin.com/in/komalvardhanlolugu/"><img src="https://img.shields.io/badge/LinkedIn-komalvardhanlolugu-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
<a href="mailto:komalsrinivasan.l@gmail.com"><img src="https://img.shields.io/badge/Email-komalsrinivasan.l%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email"/></a>
<a href="https://komalvardhan.medium.com/"><img src="https://img.shields.io/badge/Medium-komalvardhan-12100E?style=flat-square&logo=medium&logoColor=white" alt="Medium"/></a>
<a href="https://komalvardhanlolugu.substack.com"><img src="https://img.shields.io/badge/Substack-Newsletter-FF6719?style=flat-square&logo=substack&logoColor=white" alt="Substack"/></a>
<a href="https://orcid.org/0009-0004-7698-5499"><img src="https://img.shields.io/badge/ORCID-0009--0004--7698--5499-A6CE39?style=flat-square&logo=orcid&logoColor=white" alt="ORCID"/></a>
<a href="https://openreview.net/profile?id=~Komal_Vardhan_Lolugu1"><img src="https://img.shields.io/badge/OpenReview-Profile-8C1B13?style=flat-square" alt="OpenReview"/></a>

</div>

---

I study whether autonomous agents can be trusted to act. Most of my work sits where agents from different companies trade with each other, and where the tests meant to catch them failing don't.

By day I'm Lead Product Engineer at [Oraczen](https://github.com/oraczen), where I build production GenAI systems: voice agents and knowledge-graph platforms. My research is done independently. Based in Hyderabad.

## Research

| Theme | Question | Public work |
|---|---|---|
| Agent commerce protocols | How do agents owned by different companies quote, buy and settle without a trusted middleman? | [UCP](https://github.com/Universal-Commerce-Protocol/ucp) spec and conformance PRs, [OpenRFQ supplier kit](https://github.com/KomalSrinivasan/openrfq-supplier-kit) |
| Agent evals and reliability | Do our tests and graders catch what they claim to catch? | [ucp-fault-injection](https://github.com/KomalSrinivasan/ucp-fault-injection), [certified-task-factory](https://github.com/KomalSrinivasan/certified-task-factory) |
| Agent security | Where do browser agent runtimes let consent and policy checks slip? | Peer-policy and redirect fixes in [agentic-web](https://github.com/cognizant-ai-labs/agentic-web) |
| Voice and Indic AI | Can voice agents do real work in Indian languages, with the maths left to code? | [Saakh](https://github.com/KomalSrinivasan/saakh), [voice cloning benchmark](https://www.komalvardhan.com/blogs/voice-cloning-sarvam-vs-chatterbox-local-benchmark) |

## Selected work

| Project | What it is |
|---|---|
| [ucp-fault-injection](https://github.com/KomalSrinivasan/ucp-fault-injection) | Injects 11 hand-written faults into the Universal Commerce Protocol reference server. Its own tests caught 8, the conformance suite caught 9, and each missed faults the other found. |
| [certified-task-factory](https://github.com/KomalSrinivasan/certified-task-factory) | Turns a pinned release of pallets/click into Harbor coding tasks and refuses to ship one until it proves five properties, including resistance to reward hacks. Built for the Innodata AI Hackathon. |
| [Saakh](https://github.com/KomalSrinivasan/saakh) | Kisan Credit Card loan appraisal on a phone for cooperative bank officers. AI reads land records and voice in 22 Indian languages, a rules engine computes every rupee and cites the RBI paragraph, the officer decides. Live voice version: [saakh-live](https://github.com/KomalSrinivasan/saakh-live). |
| [LastLine](https://github.com/KomalSrinivasan/lastline) | Predicts antibiotic resistance drug by drug from a bacterial genome and shows the graph path and lab evidence behind every call. Built on 13,635 lab-tested isolates. [Try it in the browser](https://lastline.komalvardhan.com). |
| [OpenRFQ supplier kit](https://github.com/KomalSrinivasan/openrfq-supplier-kit) | Lets a supplier answer an agent-run RFQ from their own static site. |

## Open source

| Project | Contribution | PRs |
|---|---|---|
| [Universal Commerce Protocol](https://github.com/Universal-Commerce-Protocol) | Buyer-side conformance tests, spec and sample fixes, working drafts for B2B reconciliation and multi-supplier RFQ extensions | 4 merged, 8 open |
| [agentic-web](https://github.com/cognizant-ai-labs/agentic-web) | OpenRFQ in the site directory, tool-call fix, peer-policy and redirect hardening | 2 merged, 4 open |
| [drift-ui](https://github.com/drift-ui/ui) | Components for a shadcn-compatible registry | 11 merged |
| [OpenMed](https://github.com/maziyarpanahi/openmed) | Deterministic audio and image pipeline utilities for on-device clinical AI | 5 merged |
| [Dograh](https://github.com/dograh-hq/dograh) | Workflow runs for invited org members in an open-source voice AI platform | 1 merged |
| [NANDA Index](https://github.com/projnanda/nanda-index-v2) | Agent registry interop fixes | 2 open |

[All my pull requests](https://github.com/pulls?q=is%3Apr+author%3AKomalSrinivasan+-user%3AKomalSrinivasan+-user%3Aoraczen+-user%3APowerUp-by-KV)

## GitHub activity

Last 12 months: **4,200+ contributions**, **750+ pull requests** and **130+ code reviews** across 41 repositories (private work included).

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=KomalSrinivasan&theme=dark&hide_border=true&background=00000000" />
  <img src="https://streak-stats.demolab.com/?user=KomalSrinivasan&theme=default&hide_border=true&background=00000000" alt="GitHub contribution streak for KomalSrinivasan" />
</picture>

<img src="https://ghchart.rshah.org/2f81f7/KomalSrinivasan" alt="GitHub contribution graph for KomalSrinivasan, last 12 months" width="100%" />

</div>

## Writing

- [I attacked my own graders first. 30 of 45 reward hacks scored a perfect 1.0.](https://www.komalvardhan.com/blogs/hack-proof-graders)
- [I put an LLM on top of my knowledge graph. It bought 2.7 points for 12x the cost.](https://www.komalvardhan.com/blogs/graph-vs-llm-vs-vector-lastline)
- [I cloned my voice with Sarvam and a free local model. The loser got the job.](https://www.komalvardhan.com/blogs/voice-cloning-sarvam-vs-chatterbox-local-benchmark)

More at [komalvardhan.com/blogs](https://www.komalvardhan.com/blogs). Also on [Medium](https://komalvardhan.medium.com/) and [Substack](https://komalvardhanlolugu.substack.com).

## Toolkit

**Languages:** Python, TypeScript · **Agents and LLMs:** LangGraph, LlamaIndex, OpenAI and Azure OpenAI Realtime, local inference (llama.cpp, MLX) · **Product:** Next.js, FastAPI, Supabase, Neo4j, Postgres · **Infra:** Azure (AKS), AWS, Cloudflare, Docker, Kubernetes, Terraform

**Certifications:** Claude Certified Architect, Foundations (Anthropic) · Microsoft Certified: DevOps Engineer Expert · Microsoft Certified: Azure Developer Associate

## Get in touch

Open to research collaborations, reviewing, and conversations on agent protocols and evals.

**Email:** [komalsrinivasan.l@gmail.com](mailto:komalsrinivasan.l@gmail.com) · **LinkedIn:** [komalvardhanlolugu](https://www.linkedin.com/in/komalvardhanlolugu/)

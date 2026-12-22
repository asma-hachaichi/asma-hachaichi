<img src="https://capsule-render.vercel.app/api?type=waving&height=200&color=0:0f0c29,50:302b63,100:8b5cf6&text=Asma%20Hachaichi&fontColor=ffffff&fontSize=52&fontAlignY=38&desc=AI%20Engineer%20%E2%80%A2%20Agentic%20Systems%20%E2%80%A2%20MCP&descAlignY=60&descSize=18&animation=fadeIn" width="100%" alt="Asma Hachaichi" />

<div align="center">

<a href="https://github.com/asma-hachaichi"><img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=18&pause=1200&color=A78BFA&center=true&vCenter=true&width=640&lines=Building+MCP+servers+that+plug+Claude+into+real+products;Designing+multi-agent+systems+with+LangGraph;Testing+LLM+tools+with+real+models+in+the+loop" alt="Typing intro" /></a>

<br/>

<a href="https://www.linkedin.com/in/asma-hachaichi-4a194916a/"><img src="https://img.shields.io/badge/LinkedIn-0f0c29?style=for-the-badge&logo=linkedin&logoColor=a78bfa" alt="LinkedIn" /></a>
<a href="https://asma-hachaichi.github.io/portfolio/"><img src="https://img.shields.io/badge/Portfolio-0f0c29?style=for-the-badge&logo=githubpages&logoColor=a78bfa" alt="Portfolio" /></a>
<a href="https://www.kaggle.com/asmahachaichi"><img src="https://img.shields.io/badge/Kaggle-0f0c29?style=for-the-badge&logo=kaggle&logoColor=a78bfa" alt="Kaggle" /></a>

</div>

<br/>

```ts
const asma = {
  role:      "AI Engineer",
  focus:     ["Agentic AI", "Model Context Protocol", "LLM evaluation"],
  shipping:  "A production MCP server with 30+ agent tools, plus a public Claude plugin and skill",
  languages: ["TypeScript", "Python"],
  openTo:    "Conversations about agentic AI, MCP and LLM tooling",
};
```

## Currently

I build agentic AI for a sales-outreach product, where AI agents run email campaigns. I own its **Model Context Protocol (MCP) server** end to end, so people can run their whole account from Claude and other AI clients.

- **MCP server and AI client sign-in.** A shared tool layer with redaction, audit logging, retries and rate limits, so an AI client only sees what it should.
- **30+ agent tools.** Reporting, a review inbox, lead diagnostics, campaign setup, page and video templates, and sandboxed rehearsals that test a campaign without emailing anyone.
- **Model-in-the-loop evals.** A harness that runs a real model against every tool on every pull request, so a change can't quietly break how Claude uses it.
- **Claude plugin and skill.** Shipped publicly, and installs in Claude Code, Claude Desktop and claude.ai.
- **CRM integrations.** Salesforce and HubSpot sync, with campaign safety pauses and health checks.

## Selected work

<table>
<tr>
<td colspan="2" valign="top">

**MCP Server and Claude Plugin** `private`<br/>
<sub>The MCP server for a sales-outreach product where AI agents run email campaigns: 30+ agent tools in production, a real model run against every tool on every pull request, and the public Claude plugin and skill that drive it.</sub><br/>
<sub><code>MCP</code> <code>Claude</code> <code>TypeScript</code> <code>Evals</code></sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

[**toolshift**](https://github.com/asma-hachaichi/toolshift)<br/>
<sub>Shows whether a pull request changes which MCP tools a model picks, before it is merged. In its example, shortening one tool description took that tool's pick rate from 30 of 30 to 0 of 30.</sub><br/>
<sub><code>MCP</code> <code>Evals</code> <code>GitHub Action</code> <code>Python</code> <code>PyPI</code></sub>

</td>
<td width="50%" valign="top">

[**datalint-mcp**](https://github.com/asma-hachaichi/datalint-mcp)<br/>
<sub>An MCP server and Claude plugin that audits data quality, from duplicates and outliers to broken keys and personal data, tested with model-in-the-loop evals.</sub><br/>
<sub><code>MCP</code> <code>Claude</code> <code>Evals</code> <code>Python</code> <code>PyPI</code></sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

**AI-Powered Data Qualifier** `private`<br/>
<sub>A multi-agent system that audits datasets: profiling, statistics, text quality, key integrity and PII detection, with thresholds it learns to tune itself.</sub><br/>
<sub><code>LangGraph</code> <code>Presidio</code> <code>PyOD</code> <code>ChromaDB</code></sub>

</td>
<td width="50%" valign="top">

**Medical Assistant** `private`<br/>
<sub>Document Q&A, medical entity extraction, summarization and PDF reports.</sub><br/>
<sub><code>Mistral</code> <code>spaCy</code> <code>BART</code></sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

[**LangChain RAG Chatbot**](https://github.com/asma-hachaichi/LangChain-RAG-Chatbot)<br/>
<sub>A context-aware Q&A chatbot built on retrieval-augmented generation.</sub><br/>
<sub><code>LangChain</code> <code>RAG</code></sub>

</td>
<td width="50%" valign="top">

[**AutoML Builder**](https://github.com/asma-hachaichi/AutoML-Builder)<br/>
<sub>An API that builds regression and classification models from any dataset.</sub><br/>
<sub><code>Python</code> <code>AutoML</code></sub>

</td>
</tr>
</table>

## Toolkit

<table>
<tr>
<td width="140"><b>AI and LLM</b></td>
<td>
<img src="https://img.shields.io/badge/Claude-1a1a2e?style=flat-square&logo=anthropic&logoColor=D97757" alt="Claude" />
<img src="https://img.shields.io/badge/MCP-1a1a2e?style=flat-square&logo=anthropic&logoColor=white" alt="MCP" />
<img src="https://img.shields.io/badge/LangChain-1a1a2e?style=flat-square&logo=langchain&logoColor=white" alt="LangChain" />
<img src="https://img.shields.io/badge/LangGraph-1a1a2e?style=flat-square&logo=langgraph&logoColor=white" alt="LangGraph" />
<img src="https://img.shields.io/badge/Vercel_AI_SDK-1a1a2e?style=flat-square&logo=vercel&logoColor=white" alt="Vercel AI SDK" />
<img src="https://img.shields.io/badge/Vertex_AI-1a1a2e?style=flat-square&logo=googlecloud&logoColor=4285F4" alt="Vertex AI" />
<img src="https://img.shields.io/badge/Hugging_Face-1a1a2e?style=flat-square&logo=huggingface&logoColor=FFD21E" alt="Hugging Face" />
<img src="https://img.shields.io/badge/ChromaDB-1a1a2e?style=flat-square" alt="ChromaDB" />
</td>
</tr>
<tr>
<td><b>ML and data</b></td>
<td>
<img src="https://img.shields.io/badge/scikit--learn-1a1a2e?style=flat-square&logo=scikitlearn&logoColor=F7931E" alt="scikit-learn" />
<img src="https://img.shields.io/badge/spaCy-1a1a2e?style=flat-square&logo=spacy&logoColor=09A3D5" alt="spaCy" />
<img src="https://img.shields.io/badge/pandas-1a1a2e?style=flat-square&logo=pandas&logoColor=white" alt="pandas" />
<img src="https://img.shields.io/badge/H2O_AutoML-1a1a2e?style=flat-square" alt="H2O AutoML" />
<img src="https://img.shields.io/badge/Streamlit-1a1a2e?style=flat-square&logo=streamlit&logoColor=FF4B4B" alt="Streamlit" />
</td>
</tr>
<tr>
<td><b>Engineering</b></td>
<td>
<img src="https://skillicons.dev/icons?i=ts,py,js,react,docker,terraform,cloudflare,gcp,postgres,githubactions,flutter,firebase&theme=dark" alt="Engineering stack" />
</td>
</tr>
</table>

## Activity

<div align="center">

<img src="https://streak-stats.demolab.com?user=asma-hachaichi&hide_border=true&background=0d1117&ring=8b5cf6&fire=a78bfa&currStreakLabel=a78bfa&sideLabels=c9d1d9&currStreakNum=ffffff&sideNums=ffffff&dates=8b949e" alt="GitHub streak" />

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&height=110&section=footer&color=0:8b5cf6,50:302b63,100:0f0c29" width="100%" alt="" />

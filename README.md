<p align="center">
  <img src="./assets/banner.png" alt="Parth Sharma - AI Systems, LLM Inference, Agent Infrastructure" width="100%" />
</p>

<p align="center">
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=18&duration=3200&pause=1000&color=38BDF8&center=true&vCenter=true&width=680&lines=Building+low-latency+voice+and+multi-agent+AI+systems;Contributing+to+vLLM+model+loading+and+inference+internals;Shipping+FastAPI%2C+RAG+pipelines%2C+and+production+ML+infra" alt="Typing SVG" />
  </a>
</p>

<p align="center">
  <a href="https://github.com/ParthSharma-2"><img src="https://img.shields.io/badge/GitHub-0d1117?style=for-the-badge&logo=github&logoColor=white" height="28" alt="GitHub" /></a>
  <a href="https://www.linkedin.com/in/parth-sharma-work"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" height="28" alt="LinkedIn" /></a>
  <img src="https://komarev.com/ghpvc/?username=ParthSharma-2&label=Profile+Views&color=0ea5e9&style=for-the-badge" height="28" alt="Profile views" />
</p>

---

### About Me

I'm an AI systems and ML infrastructure builder focused on what happens when LLM prototypes hit real traffic: latency budgets, voice streaming over telephony, checkpoint validation, and predictable multi-agent workflows.

- **Currently:** Working on LLM inference internals and production agent pipelines (including an open PR in [`vllm-project/vllm#73106`](https://github.com/vllm-project/vllm/pull/73106) fixing unquantized weight-loading validation).
- **Building with:** Python, FastAPI, PyTorch, LangGraph, Pipecat, Qdrant/ChromaDB, PostgreSQL, and Docker.
- **Open to:** AI/ML Systems Engineering roles, open-source collaboration, and hard infrastructure problems.

---

### Open-Source Contributions

- **[`vllm-project/vllm` PR #73106](https://github.com/vllm-project/vllm/pull/73106)** *(under review, fixes [#73091](https://github.com/vllm-project/vllm/issues/73091))*: Fixed `DefaultModelLoader.track_weights_loading` silently exempting unquantized linear-layer parameters from missing-weight checks, updated `as_seq_cls_model` to record `score.bias` in `loaded_weights`, and added regression tests.

---

### Flagship Projects *(click to expand)*

<details open>
<summary><strong>1. VoiceRAG-Telephony</strong> : Real-time multilingual Voice AI agent over Twilio</summary>
<br />

- **Problem:** Voice agents break down fast when ASR, RAG retrieval, LLM inference, and TTS add up to noticeable conversational lag.
- **Stack:** Pipecat, Deepgram, Groq, ElevenLabs, Qdrant, Twilio.
- **Repo:** [`ParthSharma-2/VoiceRAG-Telephony`](https://github.com/ParthSharma-2/VoiceRAG-Telephony)

</details>

<details>
<summary><strong>2. ml-inference-platform</strong> : Production ML model serving service</summary>
<br />

- **Focus:** End-to-end model serving built with FastAPI, PostgreSQL, Alembic migrations, Docker, automated tests, and CI/CD.
- **Repo:** [`ParthSharma-2/ml-inference-platform`](https://github.com/ParthSharma-2/ml-inference-platform)

</details>

<details>
<summary><strong>3. Finsight-AI</strong> : Multi-agent financial research &amp; RAG platform</summary>
<br />

- **Focus:** Multi-agent financial intelligence using LangGraph, Groq LLM, ChromaDB RAG, and yFinance, deployed on AWS EC2 to compare stocks and query custom research docs.
- **Repo:** [`ParthSharma-2/Finsight-AI`](https://github.com/ParthSharma-2/Finsight-AI)

</details>

<details>
<summary><strong>4. SRE-Incident-Triage-Runbook-Agent</strong> : Automated incident triage &amp; runbook execution</summary>
<br />

- **Focus:** Agentic workflow for triaging production incidents and matching them against operational runbooks.
- **Repo:** [`ParthSharma-2/SRE-Incident-Triage-Runbook-Agent`](https://github.com/ParthSharma-2/SRE-Incident-Triage-Runbook-Agent)

</details>

<details>
<summary><strong>5. Gravitas &amp; BTC-Options-Straddle</strong> : Quantitative &amp; systems experiments</summary>
<br />

- **Gravitas:** [`ParthSharma-2/Gravitas`](https://github.com/ParthSharma-2/Gravitas)
- **BTC-Options-Straddle:** [`ParthSharma-2/BTC-Options-Straddle`](https://github.com/ParthSharma-2/BTC-Options-Straddle)

</details>

---

### Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,ts,js,bash,pytorch,tensorflow,fastapi,postgres,mysql,docker,aws,react,nodejs,express,dynamodb,firebase,opencv,git&perline=9" alt="Tech Stack" />
</p>

---

### GitHub Activity

<p align="center">
  <img height="210" src="https://github-readme-activity-graph.vercel.app/graph?username=ParthSharma-2&bg_color=0d1117&color=38bdf8&line=34d399&point=ffffff&area=true&hide_border=true" alt="Activity Graph" />
</p>

<p align="center">
  <img height="170" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=ParthSharma-2&theme=github_dark" alt="GitHub Stats" />
  <img height="170" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=ParthSharma-2&theme=github_dark" alt="Top Languages" />
</p>

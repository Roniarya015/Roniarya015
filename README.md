### Hi, I'm Rohan 👋

I'm a data scientist and ML/AI engineer in **Leipzig, Germany**, with an MSc in Computer Science (Big Data & AI). I build machine-learning systems that hold up on real data, and I test where they break.

**Looking for:** Data Scientist or ML/AI Engineer roles.

---

#### Featured projects

**[How LLM agents fail under hostile conditions](https://github.com/Roniarya015/llm-agents-hostile-conditions)** (my MSc thesis)
I tested a Llama 3.3 70B agent as an irrigation manager inside a physical crop simulator (DSSAT), over ~1,050 seasons and ~9,200 decisions under escalating climate stress.
The main finding, the *Blind Budget Paradox*: the agent that could see its water budget never hallucinated, yet lost crops. The same agent without that information hallucinated in 74% of its decisions and saved all of them.

**[Irish property valuation from public data](https://github.com/Roniarya015/irish-property-valuation)**
A valuation model trained on 700,000+ public sales from the Property Price Register, adjusted with the CSO price index. It uses leak-free local price features, a time-based test on the most recent year, and calibrated 80% price ranges. It also includes a demonstration of how a leaky feature makes the model look better than it really is.

**[Client onboarding automation (n8n)](https://github.com/Roniarya015/n8n-client-onboarding)**
Two n8n workflows that take a new client from intake form to signed, filed paperwork: Drive folders, DocuSeal e-signature, Gmail and a Google Sheets tracker. Built so that retried webhooks and duplicate form submissions can't create duplicate work. A generic version of an automation I built at work.

**[Dark-web listing analysis: two kinds of leakage](https://github.com/Roniarya015/darkweb-listing-analysis)**
My first version of this classifier scored a perfect 1.000. This rebuild shows why: the "legal" data was mostly book titles, so the model flagged even a plain MacBook description as illicit. It then measures an honest task (20 listing categories), where testing on unseen vendors drops macro-F1 from 90 to 73.

#### Industry work (AI Automation Engineer, 4Property)

- **Property valuation model:** gradient boosting on 130,000+ Irish sales, with a **9.6% median error** on the most recent year of sales (down from 24–30%). When data leakage was suspected, I tested three possible sources; a time-based test exposed an undervaluation bias in rising markets, which I fixed by training on an inflation-adjusted target.
- **Agent-performance dashboard:** SQL Server, Grafana and Docker on live CRM data. It runs on the company's own server, is used by a client agency, and has been handed over to the CRM vendor for integration.
- **Workflow automation:** end-to-end client onboarding with n8n and document-signing APIs, replacing a manual process that took several days.

*This is company code, so it isn't public. I'm happy to walk through it in an interview.*

#### Tools I use

Python · SQL · scikit-learn · PyTorch · pandas · Apache Spark · Docker · Azure · Grafana · Power BI · n8n · REST APIs

---

📫 [LinkedIn](https://www.linkedin.com/in/roniarya051)

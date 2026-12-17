# Gonzalo Moreno

**Senior QA Automation Engineer · QA Architect** · Madrid, Spain

I build test automation frameworks and evaluate AI systems. I've spent 10+ years in QA across banking, telecom, retail and cybersecurity.

**[Would you ship this chatbot?](https://github.com/gonzaloMorenoc/ai-testing-lab/blob/main/modules/20-end-to-end-case/tests/test_end_to_end_flow.py#L55-L74)** In this simulated incident, a chatbot becomes less faithful to its sources after a prompt change. Its score falls from 0.91 to 0.76. See which check would block the release, then [read the incident walkthrough in Spanish](https://ai-testing-lab.vercel.app/modulos/20-end-to-end-case.html).

## Try a QA problem

- **[AI Testing Lab](https://github.com/gonzaloMorenoc/ai-testing-lab)** · Explore 20 pytest modules, from retrieval quality to drift. The fast tests use deterministic examples and need no API key. [Lab guide](https://ai-testing-lab.vercel.app/) · [QA manual in Spanish](https://ai-testing-lab.vercel.app/manual.html)
- **[Mnemo](https://github.com/gonzaloMorenoc/Mnemo#pru%C3%A9balo)** · See how a QA team hands over failure history and test decisions. Open the sample handover record under *Pruébalo* to verify it without an account.
- **[SmartVisionQA](https://github.com/gonzaloMorenoc/smartVisionQA)** · A pixel comparison decides pass or fail. A local vision model explains the changes. [Inspect the screenshots and check the explanation](https://gonzalomorenoc.github.io/smartVisionQA/comparisons/v1-vs-v2/desktop/report.html). The pages differ on purpose. Can you spot a claim the screenshots don't support?
- **[LLM Eval Lab](https://github.com/gonzaloMorenoc/llm-eval-lab#regression-gate-cicd)** · Compare chatbot evaluations against a baseline and decide when a regression should block a pull request.

<details>
<summary><strong>Run the five incident tests locally</strong></summary>

Start in a fresh Python 3.11+ virtual environment. The example uses simulated data.

```bash
git clone https://github.com/gonzaloMorenoc/ai-testing-lab.git
cd ai-testing-lab
python -m pip install pytest pytest-asyncio
python -m pytest modules/20-end-to-end-case/tests/test_end_to_end_flow.py -v
```

Look for `test_incident_flow_blocks_v3_2`. It passes when the release check rejects the regression.

</details>

## About my work

I design web and API test suites with Python, Java, TypeScript, Playwright and REST Assured. I also build products, including [EquiGuardia](https://equiguardia.com/), a scheduling tool used by more than 200 doctors across more than 10 hospitals in Spain.

Other projects include [IstqbExaminator](https://github.com/gonzaloMorenoc/IstqbExaminator), an unofficial study tool for ISTQB® Testing with Generative AI, [VortexArenaAI](https://vortexarenaai.com/), an interactive AI learning platform, and [CazaRelojes](https://www.cazarelojes.com/), a watch price tracker that estimates total purchase costs.

ISTQB · CTFL · CT-TAS · CT-MAT · CT-GenAI

**Found a case where an evaluator gets it wrong?** [Share a synthetic example](https://github.com/gonzaloMorenoc/ai-testing-lab/blob/main/CONTRIBUTING.md) with the expected result and the score you observed.

[Portfolio](https://gonzalomorenoc.es/) · [LinkedIn](https://www.linkedin.com/in/gonzalomorenoc/) · [Email](mailto:gonzalomorenocominero@gmail.com) · [All repositories](https://github.com/gonzaloMorenoc?tab=repositories)

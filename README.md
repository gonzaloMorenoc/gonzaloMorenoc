<p align="center">
  <a href="https://gonzalomorenoc.es/"><img src="./assets/gonzalo-moreno.webp" width="100%" alt="Gonzalo Moreno · QA Automation and AI Testing. A close-up engraving of a mechanical watch movement."></a>
</p>

<p align="center">
  <strong>Senior QA Automation Engineer &amp; QA Architect</strong> · Madrid, Spain<br>
  I’ve spent 10+ years testing software, from banking APIs to AI chatbots.
</p>

<p align="center">
  <a href="https://gonzalomorenoc.es/">Portfolio</a> &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/gonzalomorenoc/">LinkedIn</a> &nbsp; · &nbsp;
  <a href="mailto:gonzalomorenocominero@gmail.com">Email</a>
</p>

<p align="center">
  <a href="https://github.com/gonzaloMorenoc/ai-testing-lab"><img src="./assets/ai-testing-lab.webp" width="28%" alt="I. AI Testing Lab repository — microscope"></a>
  <a href="https://github.com/gonzaloMorenoc/Mnemo"><img src="./assets/mnemo.webp" width="28%" alt="II. Mnemo repository — typewriter"></a><br>
  <a href="https://github.com/gonzaloMorenoc/smartVisionQA"><img src="./assets/smartvisionqa.webp" width="28%" alt="III. SmartVisionQA repository — twin-lens camera"></a>
  <a href="https://vortexarenaai.com/qa"><img src="./assets/vortexarenaai.webp" width="28%" alt="IV. VortexArenaAI testing simulator — astrolabe"></a>
</p>

<div align="center">
<details>
<summary><em>Can you spot the bug in each print?</em></summary>

<p>Look closely at the microscope, the typewriter, the camera and the astrolabe.</p>

<p><img src="./assets/ai-testing-lab.webp" width="600" alt="The beetle sits on the microscope stage, just below the objective lens."></p>
<p><img src="./assets/mnemo.webp" width="600" alt="The beetle is printed on the sheet of paper in the typewriter."></p>
<p><img src="./assets/smartvisionqa.webp" width="600" alt="The beetle perches above the upper lens, on the left edge of the camera."></p>
<p><img src="./assets/vortexarenaai.webp" width="600" alt="The beetle clings to the right rim of the astrolabe."></p>

</details>
</div>

### I. Would you ship this chatbot?

In this simulation, an insurance chatbot gets a new prompt on 5% of traffic. All **68 tests pass**, but the chatbot invents coverage details. Faithfulness drops from **0.91 to 0.76**. Would you roll back the change?

[Investigate the incident in VortexArena](https://vortexarenaai.com/qa/caso-01) in Spanish, then [inspect the test in AI Testing Lab](https://github.com/gonzaloMorenoc/ai-testing-lab/blob/f143568880fa055fb50d96818d21eef8077b4977/modules/20-end-to-end-case/tests/test_end_to_end_flow.py#L55-L74) that would have blocked the release.

<details>
<summary>Run five tests without an API key</summary>

Start in a fresh Python 3.11+ virtual environment.

```bash
git clone https://github.com/gonzaloMorenoc/ai-testing-lab.git
cd ai-testing-lab
python -m pip install pytest pytest-asyncio
python -m pytest modules/20-end-to-end-case/tests/test_end_to_end_flow.py -v
```

Look for `test_incident_flow_blocks_v3_2`. It passes when the staging check blocks the release. The [incident report in Spanish](https://ai-testing-lab.vercel.app/modulos/20-end-to-end-case.html) explains how a merge silently disabled a check.

[Browse all 20 modules](https://github.com/gonzaloMorenoc/ai-testing-lab/tree/main/modules) · [![AI Testing Lab CI](https://github.com/gonzaloMorenoc/ai-testing-lab/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/gonzaloMorenoc/ai-testing-lab/actions/workflows/ci.yml)

</details>

### II. Why did one refund go through twice?

A network timeout leaves a customer with two €24 refunds. In [Mnemo](https://github.com/gonzaloMorenoc/Mnemo), you take over checkout testing. [Trace the duplicate refund](https://mnemo-beta-one.vercel.app/demo#comercio) through past failures and team decisions, then decide what the next tester needs to know.

All three demos are in Spanish and require no account. You can also investigate [concurrent bank transfers](https://mnemo-beta-one.vercel.app/demo#banca) or [a double insurance deductible](https://mnemo-beta-one.vercel.app/demo#seguros).

<details>
<summary>What does a signed QA handover prove?</summary>

Open [María’s handover to Pablo under *Pruébalo*](https://github.com/gonzaloMorenoc/Mnemo#pru%C3%A9balo). The signature lets Pablo check whether the record has changed since Mnemo issued it. It can’t tell him whether María left anything out.

[Open the verifier](https://mnemo-beta-one.vercel.app/verify) · [![Mnemo backend CI](https://github.com/gonzaloMorenoc/Mnemo/actions/workflows/backend-ci.yml/badge.svg?branch=main)](https://github.com/gonzaloMorenoc/Mnemo/actions/workflows/backend-ci.yml)

</details>

### III. Can you trust the screenshot description?

[SmartVisionQA](https://github.com/gonzaloMorenoc/smartVisionQA) compares pixels to decide whether the test passes. A local vision model explains the changes. [Open the report](https://gonzalomorenoc.github.io/smartVisionQA/comparisons/v1-vs-v2/desktop/report.html) and check whether the buttons say what the model claims.

<details>
<summary>Check the HTML</summary>

The second page has exactly two buttons, [“Start Free Trial” and “View Demo”](https://github.com/gonzaloMorenoc/smartVisionQA/blob/16fe41c6e535c202a321fcbb8234d96fb6650425/demo/page_v2.html#L214-L215). The model’s wording can change between runs.

Here’s a separate run comparing v1 and v3 with the model switched off. The test still catches the new banner and the layout shift.

![SmartVisionQA report comparing v1 with v3. A new banner shifts the content down. The pixel comparison fails with 36.40% of pixels changed.](./assets/visual-diff.webp)

[![SmartVisionQA CI](https://github.com/gonzaloMorenoc/smartVisionQA/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/gonzaloMorenoc/smartVisionQA/actions/workflows/ci.yml)

</details>

### IV. Who tests the AI that grades your work?

A nonsense answer scores **90**. Can you get the same grader to reject a correct answer? [Audit the grader in VortexArenaAI](https://vortexarenaai.com/qa/caso-02) and download your findings.

<details>
<summary>Try a boundary test</summary>

Write a short answer that meets all four criteria. Add a few sentences without changing the substance. Does the score change even though the rubric sets no minimum length?

I built [VortexArenaAI](https://vortexarenaai.com/) to teach AI through interactive missions. The [QA simulator](https://vortexarenaai.com/qa) offers two 10-minute investigations in Spanish. You can try both without an account.

</details>

<p align="center"><img src="./assets/escapement.svg" width="420" alt=""></p>

<a href="https://ai-testing-lab.vercel.app/manual.html"><img align="right" width="106" src="./assets/manual.webp" alt="Cover of Gonzalo Moreno Cominero’s QA handbook"></a>

### Manual de QA para Sistemas de Inteligencia Artificial

I wrote this handbook in Spanish. Start with **Appendix D** for the chatbot investigation, explore [the 20 lab modules](https://ai-testing-lab.vercel.app/), or try the **45 questions** in Appendix A before your next QA interview.

[Get the free PDF](https://ai-testing-lab.vercel.app/manual-qa-ia.pdf) · [Contents](https://ai-testing-lab.vercel.app/manual.html) · 2nd edition · 193 pages

### Beyond the lab

More than 200 doctors across 10+ hospitals in Spain use [EquiGuardia](https://equiguardia.com/) to schedule on-call shifts.

The watch movement in the banner is a nod to [CazaRelojes](https://www.cazarelojes.com/). I built it to work out what a watch really costs after shipping, customs and servicing.

For QA teams, [LLM Eval Lab](https://github.com/gonzaloMorenoc/llm-eval-lab#regression-gate-cicd) checks pull requests against a chatbot baseline. For candidates, [IstqbExaminator](https://github.com/gonzaloMorenoc/IstqbExaminator) offers unofficial practice exams for CT-GenAI.

<p align="center">
  <img src="./assets/languages.svg" width="308" alt="Languages I use · Python, Java, TypeScript">
  <img src="./assets/testing.svg" width="308" alt="Test automation · pytest, Playwright, REST Assured">
</p>
<p align="center">
  <img src="./assets/istqb-core.svg" width="308" alt="ISTQB certifications · Foundation Level (CTFL) and Test Automation Strategy (CT-TAS)">
  <img src="./assets/istqb-specialist.svg" width="308" alt="ISTQB certifications · Mobile Application Testing (CT-MAT) and Testing with Generative AI (CT-GenAI)">
</p>

<p align="center">
  <strong>Found a case where an evaluator gets it wrong?</strong><br>
  <a href="https://github.com/gonzaloMorenoc/ai-testing-lab/blob/main/CONTRIBUTING.md">Send me a synthetic example</a> with the score you expected and the one you got.
</p>

<p align="center">
  <a href="https://github.com/gonzaloMorenoc?tab=repositories"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fusers%2FgonzaloMorenoc&amp;query=%24.public_repos&amp;label=Public%20repos&amp;style=flat-square&amp;labelColor=08263a&amp;color=10656c" alt="All public repositories"></a>
  <a href="https://github.com/gonzaloMorenoc?tab=repositories&amp;sort=stargazers"><img src="https://img.shields.io/github/stars/gonzaloMorenoc?style=flat-square&amp;label=Stars&amp;labelColor=08263a&amp;color=10656c" alt="Stars across my repositories"></a>
</p>

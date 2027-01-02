<p><a href="https://sophia-ize-iyamu.pages.dev"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg"><img src="assets/header-light.svg" width="100%" alt="Sophia Ize-Iyamu. ML / AI, Robots, Animation. A driverless haul truck finds its position, plans a route, detects the tanks, fences and site office in its way, and dumps oil sand at a crusher."></picture></a></p>

<p align="center">
  <a href="https://sophia-ize-iyamu.pages.dev"><img src="assets/link-portfolio.svg" height="28" alt="Portfolio"></a>
  <a href="https://sophia-ize-iyamu-eng.pages.dev"><img src="assets/link-engineering.svg" height="28" alt="Engineering"></a>
  <a href="https://www.linkedin.com/in/sophia-ize-iyamu/"><img src="assets/link-linkedin.svg" height="28" alt="LinkedIn"></a>
  <a href="https://huggingface.co/sophia-ize-iyamu"><img src="assets/link-huggingface.svg" height="28" alt="Hugging Face"></a>
  <a href="mailto:sophia@ize-iyamu.com"><img src="assets/link-email.svg" height="28" alt="Email"></a>
</p>

I fine-tune and evaluate language models, and I build robots that plan routes and pick up objects. My fine-tune raised a 0.5B model's accuracy from 38.2% to 84.6% on 500 held-out finance headlines. I have a degree in mechanical engineering and I'm finishing an MBA, both at the University of Toronto.

## Robots

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/robots-collage-dark.webp"><img align="right" width="46%" src="assets/robots-collage-light.webp" alt="4 looping CAD animations. The aortic lump finder moves along its 3 axes, then scans a simulated piece of aortic wall with ultrasound. A hidden lump shows up as a dark spot, the robot circles it, and the sample is sliced there to show the lump inside. The maze rover finds an orange block and delivers it. The chess gantry moves along its 3 axes, then moves a rook to give checkmate. The pancake arm's 1,000 simulated test runs play at once, and the floor turns green under the 991 that put the pancake in the right place and red under the other 9. Then the view zooms in on 1 arm as its 5 joints turn and it flips and serves a pancake. Each robot comes apart and goes back together."></picture>

**[Aortic lump finder](https://github.com/sophia-ize-iyamu/aortic-lump-finder)**: a benchtop robot I'm designing for aneurysm research. It scans a small sample of aortic wall with 50&nbsp;MHz ultrasound, looks for dark spots that could be hidden lumps, and shows where to slice it for the microscope. So far, it's a CAD design and a simulation.

**[Autonomous maze rover](https://github.com/sophia-ize-iyamu/autonomous-maze-rover)**: from a random start, it finds a block and delivers it. It matches ultrasonic readings to a stored map, then plans its route with breadth-first search. Its final trial took **3&nbsp;min&nbsp;14&nbsp;s**, with no collisions. On our team of 4, I modeled the chassis in CAD and co-wrote the Python localization and obstacle-avoidance code.

**[Chess gantry](https://github.com/sophia-ize-iyamu/chess-gantry)**: given a move such as d1xg4, it clears the captured piece, then moves its own. I built it with a team of 4 for a course project, with Arduino C++ firmware for 3&nbsp;stepper motors and a servo gripper. The animation shows my own new version, adapted from that initial design. It lifts pieces with a magnet and hasn't been built.

**[Pancake arm](https://github.com/sophia-ize-iyamu/pancake-arm)**: a 5-joint robot arm I designed in CAD and trained in simulation, with reinforcement learning, to flip a pancake and slide it onto a plate. In 1,000 simulated tests, it flipped all 1,000 and put 991 in the right place. It hasn't been built.

<br clear="right">

## AI with measured results

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/results-quality-dark.svg">
    <img src="assets/results-quality-light.svg" width="404" alt="Fine-tuning raised accuracy on 500 held-out headlines from 38.2% to 84.6%. Answering neutral every time scores 65.2%. 1 added prompt line raised flagged unsupported claims from 11 of 24 to 24 of 24.">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/results-speed-dark.svg">
    <img src="assets/results-speed-light.svg" width="404" alt="Training with DDP on 2 T4 GPUs was 1.92x as fast as on 1. My RMSNorm kernel is 9.2x to 10.2x as fast as Hugging Face's version per call.">
  </picture>
</p>

- **[Earnings call Q&A](https://github.com/sophia-ize-iyamu/earnings-qa-service)** ([live demo](https://huggingface.co/spaces/sophia-ize-iyamu/earnings-qa-service)): my FastAPI service checks every quote word for word and flags unverified ones for review.
- **[Headline fine-tune](https://github.com/sophia-ize-iyamu/finance-headline-sentiment-dpo)** ([model](https://huggingface.co/sophia-ize-iyamu/qwen2.5-0.5b-finsent-dpo)): I trained Qwen2.5-0.5B on 2,000 preference pairs, using DPO with an SFT term and LoRA, then served it with vLLM.
- **[Multi-GPU benchmark](https://github.com/sophia-ize-iyamu/dpo-multi-gpu-benchmark)**: I timed that fine-tune under DDP, ZeRO-2 and FSDP2, and wrote an RMSNorm kernel in Triton.
- **[Quote evaluation](https://github.com/sophia-ize-iyamu/quote-faithfulness-eval)**: I checked 120 answers from 2 small models for made-up quotes and unsupported claims, in the UK AI Security Institute's Inspect framework. With 1 added prompt line, they flagged every unsupported claim but wrongly refused 1 of 24 supported ones.
- **[Voice AI interviewer](https://github.com/sophia-ize-iyamu/clocked)**: a game I built and deployed alone in 1 day, with an ElevenLabs agent, tool calls and a backup model.

## Open-source reviews

- **[Hugging Face Agents Course #809](https://github.com/huggingface/agents-course/pull/809#pullrequestreview-6569810896)**: I ran all 12 Hub Stats tools on 3 library versions. On the 2 newer ones, 0&nbsp;worked before the fix and 12 after.
- **[Inspect Evals #2491](https://github.com/UKGovernmentBEIS/inspect_evals/pull/2491#pullrequestreview-6516282310)**: I tested a contributor's scorer fix on 2,000 published answers. Wrong answers that passed fell from 189 of 1,046 to 0.

<details>
<summary><strong>More work in data, finance, manufacturing and security, plus certificates</strong></summary>
<br>

- **Data:** [lead scoring](https://github.com/sophia-ize-iyamu/lead-scoring-experiments) that beat random calling by 47% in a replay of 1,640 bank calls. [Patient survey analysis](https://github.com/sophia-ize-iyamu/member-experience-analysis) of about 4,800 U.S. hospitals, where nurse communication was the strongest driver of recommendations. [Taxi lakehouse](https://github.com/sophia-ize-iyamu/medallion-lakehouse) in PySpark and Delta Lake, with 2.96M trips checked against 14 rules.
- **Finance:** [value premium study](https://github.com/sophia-ize-iyamu/value-premium-study). Cheap U.S. stocks beat expensive ones by 5.1% a year from July 1963 to 1992 and 2.3% since, a drop that could be chance.
- **Manufacturing:** [Ember](https://github.com/sophia-ize-iyamu/ember-heater-sizer), a sizing and quoting tool for industrial heaters. [Takt](https://github.com/sophia-ize-iyamu/takt-mes-monitor), a C# and SQL shift report on downtime, first-pass yield and defects at each work center (synthetic data).
- **Security:** [quantum-safe scanner](https://github.com/sophia-ize-iyamu/quantum-safe-scanner) that finds RSA and elliptic-curve cryptography in code, with the NIST replacement for each.
- **Certificates:** [AI Fluency: Framework and foundations](https://academy.claude.com/verify/ad71cdadef75aabc221109acb08c91a4) (Anthropic), AWS Cloud Practitioner Essentials, [dbt Fundamentals](https://credentials.getdbt.com/522b334e-b573-47fe-902c-c8d5f5c2ea4c) (dbt Labs) and [Fundamentals of Agents](https://huggingface.co/datasets/agents-course/certificates/resolve/main/certificates/sophia-ize-iyamu/2026-12-27.png) (Hugging Face). Machining & Welding (George Brown), 39&nbsp;Salesforce Trailhead badges and 2&nbsp;Snowflake Hands-On Essentials workshops.

</details>

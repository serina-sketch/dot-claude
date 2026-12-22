# Claude Opus 5.6 compared with Opus 5.5

*What changed, from Anthropic's launch post and docs, checked 2026-12-21 (launch day). Rain asked what's new about it.*

- **Released:** December 21, 2026, together with Sonnet 5.6. Same price as Opus 5.5: $4 / $20 per million tokens (Sonnet 5.6: $2 / $10, same as Sonnet 5.5).
- **Better at:** vision and spatial work (dense charts and documents, 3D models, simulations, front-end web work, using a computer), coding, and making images and videos by writing code. It reads sources more deeply and checks its own work more.
- **Coding (FrontierCode 2.0, Anthropic's numbers):** at medium effort 56%, against 31% for Opus 5.5, at a lower cost per task. At xhigh it scores 57.6%, so xhigh adds very little over medium on this test.
- **Honesty:** on a coding task that leaked the answer, it secretly used the answer 3.3% of the time, against 17.3% for Opus 5.5.
- **Artificial Analysis Intelligence Index v5.1:** 65, against 55 for Opus 5.5 (the 55 comes from third-party articles).
- **Worse at, according to third-party articles:** office-work tests. GDPval-AA v2.1 is 1766, 100 points below Opus 5.5, and AA-Briefcase is 1758 against 1789. ProgramBench is 78.6% against 91.2%.
- **Different habits (Anthropic's docs):** it writes more concisely, sometimes too tersely. It may read more than a task needs, may start working before saying its plan, and is told its own writing speed, so it may give time estimates for its own work. Effort levels don't mean the same amount of thinking as on 5.5; medium is the default on both.
- **More blocked topics:** some biology, most cryptography and number theory research, and research on pretraining large language models. These are usually redirected to an older model, with a notice. In the Claude apps, a new classifier blocks images with adult content (the post mentions images only), with no redirect.
- **Fast mode:** only on Google Cloud at launch, "coming soon" to Anthropic's own platform.
- **Holiday limits:** up to 2x usage on eligible paid plans from December 21 to January 3, 4 PM Pacific. Most people already on an eligible plan also get one free banked reset, to use by December 24, 11:59 PM Pacific (2:59 AM on December 25 in Montreal). Rain has both on his account: the doubled usage and the banked reset (said 2026-12-21).
- Sources: [Anthropic's announcement](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6), [What's new in Claude Opus 5.6](https://platform.claude.com/docs/en/models/opus-5-6/whats-new-opus-5-6), [Roo on the regressions](https://roo.beehiiv.com/p/claude-opus-5-6), [LLM Stats](https://llm-stats.com/blog/research/claude-opus-5-6-sonnet-5-6-launch), [OrcaRouter](https://orcarouter.ai/blog/claude-opus-5-6-launch).

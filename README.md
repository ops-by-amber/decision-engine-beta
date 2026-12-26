# Decision Engine

**Make difficult choices clearer.**

A free, browser-based decision-making tool that helps you compare your options using transparent mathematical scoring, your priorities, and what you know (or don't know).

[**Try Decision Engine — free, no account required**](https://decision-engine-574z.onrender.com/)

[Give feedback](https://github.com/ops-by-amber/decision-engine-beta/issues/new?template=feedback.md) · [Report a bug](https://github.com/ops-by-amber/decision-engine-beta/issues/new?template=bug_report.md) · [Roadmap](docs/ROADMAP.md) · [What's new](docs/CHANGELOG.md)

**Status:** Public beta · Browser-local decision storage · No AI-generated recommendations

## See it in action

![Decision Engine results for a fictional job decision: conditional leader, weighted fit scores, and a blocked option](screenshots/decision-engine-comparison.jpg)

*Actual beta screenshot using the built-in fictional job-offer example. A choice that fails a non-negotiable requirement is blocked, regardless of its score.*

## How it works

1. **Describe your decision.** State the question and, if helpful, what is making you hesitate.
2. **Organize your options.** Record your possible choices and outcomes, known facts, unknown variables, and non-negotiable requirements.
3. **Set your priorities.** Choose what matters to you and rate how well each option fits.
4. **Compare the results.** See weighted fit scores, unresolved requirements, and the effect of incomplete information.

The guided workflow keeps things simple. More advanced comparison and review tools are available when you need them.

<details>
<summary>See the starting screen</summary>

![Decision Engine starting screen with a privacy notice, decision question and hesitation prompt](screenshots/decision-engine-intake.jpg)

</details>

## What makes it different?

- **Math, not guesswork.** A weighted decision matrix compares options against your own priorities. You can see how the inputs affect the result.
- **Uncertainty is explicit.** Unknown ratings remain unknown; a recommendation is withheld when any unblocked option still has incomplete scoring.
- **Requirements come first.** A failed hard requirement blocks a choice. An unverified requirement can make a leading choice conditional.
- **Hesitation has a place, not a hidden weight.** What makes you hesitate helps you reflect but does not automatically raise or lower the score. You can explicitly choose emotional wellbeing as a priority.
- **Local-first by design.** The decision calculation and saved decision content stay in your browser. No account is needed to use the tool.

A mathematical score still depends on your judgments. The app doesn't verify your facts, invent missing information, predict outcomes, or make decisions for you.

[Read how the scoring works, with a worked example →](docs/SCORING.md)

## Help improve the beta

I'm building Decision Engine because I want a tool that actually helps people work through difficult choices without making the process more complicated than it needs to be.

If you try it, I would genuinely appreciate honest feedback: Was anything confusing? Did the results make sense? What would make it more useful?

- [Share feedback or suggest a feature](https://github.com/ops-by-amber/decision-engine-beta/issues/new?template=feedback.md)
- [Report a bug](https://github.com/ops-by-amber/decision-engine-beta/issues/new?template=bug_report.md)
- [Browse existing issues](https://github.com/ops-by-amber/decision-engine-beta/issues)

GitHub requires an account to post an issue; the live tool does not. **Issues are public.** Use fictional or anonymized examples and never include identifying, confidential, or sensitive decision details.

## Privacy and limitations

- Decision content is saved in your browser rather than uploaded to a decision database. Browser storage is not encrypted or backed up by the app. Clearing site data may remove saved decisions; exported records may contain sensitive information.
- Edit decisions in one browser tab at a time. The beta now detects changed stored data and prevents stale tabs from overwriting it; if you see a saving warning, export your changes before reloading. Browsers without Web Locks cannot guarantee atomic writes across tabs. JSON imports are limited to 2 MiB and bounded decision complexity.
- Optional usage analytics are off by default. With opt-in consent, analytics record visits and predefined interaction events, not the content of decisions. The analytics provider processes network and browser information for usage statistics. The app works with analytics off.
- This is a beta decision-support tool, not professional medical, legal, financial, mental-health, or emergency advice. Results reflect your inputs and assumptions, not a probability of success or a guaranteed outcome.

## Project and community

This public repository is the project home and feedback hub. The live beta is free to use, but its application source code and private development repository are not published here.

[Contribution guidelines](.github/CONTRIBUTING.md) · [Code of conduct](.github/CODE_OF_CONDUCT.md) · [Security policy](.github/SECURITY.md) · [Accessibility](.github/ACCESSIBILITY.md) · [Roadmap](docs/ROADMAP.md) · [Changelog](docs/CHANGELOG.md)

[**Open Decision Engine**](https://decision-engine-574z.onrender.com/)

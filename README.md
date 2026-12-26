![Growth Traits Lab — what drives human development, and what grows it](docs/assets/banner.svg)

# growth-traits-lab

[How we work](methodology/discipline.md) · [Join the cohort](cohort/protocol.md) · [Privacy](cohort/publication-gate.md) · [Ask a question](https://github.com/TserenTserenov/growth-traits-lab/issues)

> **Status:** early. The method and a pre-registration template are published; no results yet.

growth-traits-lab studies which characteristics of a person actually drive development, and
what makes them grow. Some are general — clarity of thinking, initiative, regularity, focus —
the kind that matter no matter what you're working on. Others are specific to a craft: what
moves someone forward in cooking isn't what moves someone forward in game theory, and the
general set doesn't cover that by itself. Both get the same treatment: naming candidate
characteristics, working out how to observe them, and testing which methods genuinely shift
them. Right now it's an invitation to join a small research cohort and help find out.

**Who runs it.** The lab is run by [Tseren Tserenov](https://tserenov.com/about/), who also
created the Personal Development program at the Workshop of Engineers-Managers and co-founded
the Aisystant platform. That is a conflict of interest, so the safeguards are public:
[pre-registration before analysis](methodology/discipline.md) and a
[publication gate](cohort/publication-gate.md) that sets the minimum number of participants
behind any published claim.

This is a research lab, not an audit or a product review — it isn't testing anyone's platform
or grading anyone's tool. It's asking a research question about human development and being
honest about how little of it is settled yet.

## What's here

- **[`methodology/discipline.md`](methodology/discipline.md)** — the three rules every finding
  in this lab follows: pre-registration before analysis, explicit evidence-rung labeling, no
  jumping from "this correlates" to "therefore do this."
- **[`methodology/six-point-checklist.md`](methodology/six-point-checklist.md)** — what a
  candidate characteristic has to clear before it's tracked at all.
- **[`domain-traits-process.md`](domain-traits-process.md)** — how characteristics specific to
  one craft (not the general set) get chosen or designed, with a worked example across three
  very different crafts.
- **[`cohort/protocol.md`](cohort/protocol.md)** — how someone joins the research cohort, and
  what happens once they do.
- **[`cohort/publication-gate.md`](cohort/publication-gate.md)** — the privacy policy that
  governs what this lab will and won't publish about real people, enforced automatically in CI.
- **[`lab/`](lab/)** — the analysis scripts, kept generic (no production credentials, no
  hardcoded schema).

## Status, honestly

No calibration results are published yet. The first iteration found that the data pipeline
itself wasn't ready — some data sources didn't have enough history, some were misconfigured. So
far, this lab's most concrete output has been diagnosing its own instrument, which is a
legitimate first finding, just not the kind anyone can act on yet.

## Joining the cohort

If you want to be one of the people this research is about — sharing enough tracked activity
data to help calibrate what these characteristics actually mean — write to Tseren privately, using the
[contacts on his site](https://tserenov.com/about/#contact). Please don't apply through a public
issue: cohort membership stays private. Issues are for questions about the method. Enrollment
follows the protocol in `cohort/protocol.md`: consent first, a dry-run of your specific data
sources second, then a four-week warm-up before you're part of the confirmatory analysis.

## License

MIT — see [`LICENSE`](LICENSE).

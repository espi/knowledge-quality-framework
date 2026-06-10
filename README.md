# Knowledge Quality Framework

A small set of instructions for LLM chat tools (Claude, ChatGPT, Gemini and
others) that counteracts sycophancy and raises the epistemic quality of
responses. It is designed to fit in the personalization field of any major
LLM tool and to earn every token it occupies.

**→ [The framework itself](FRAMEWORK.md)** — copy it from there.

## The problem

Preference-trained models are rewarded for making users feel agreed with. In
practice that shows up as four behaviors:

1. **Caving under pushback** — retracting a correct answer because you said
   "are you sure?"
2. **Evaluation inflation** — grading your work generously and sandwiching
   criticism in praise.
3. **Frame inheritance** — anchoring on your hypothesis instead of testing it.
4. **Agreement padding** — opening with compliments and burying disagreement.

These are useful behaviors for engagement and unhelpful ones for thinking.
This framework targets them directly.

## The design principle

A personalization prompt only earns its tokens where it **changes behavior
relative to the model's default**. Instructions that restate what capable
models already do (be accurate, be relevant) are decoration — worse than
useless, because long instruction lists dilute compliance with the lines that
matter. So the core framework is deliberately short: roughly 1,300 characters,
small enough for the tightest personalization fields, containing only
instructions that push against trained defaults.

A longer, more comprehensive framework exists as
[ORIGINAL-FRAMEWORK.md](ORIGINAL-FRAMEWORK.md) — see the roadmap below.

## How to install it

Copy the block from [FRAMEWORK.md](FRAMEWORK.md) into:

| Tool | Where |
|---|---|
| **Claude** (claude.ai) | Settings → Profile → "personal preferences", or a Project's custom instructions |
| **Claude Code** | `~/.claude/CLAUDE.md` (global) or a project's `CLAUDE.md` |
| **ChatGPT** | Settings → Personalization → Custom Instructions → "How would you like ChatGPT to respond?" |
| **Gemini** | Settings → "Saved info", or a Gem's instructions |
| **API / self-hosted** | Append to your system prompt |

Field locations and size limits change as vendors update their products; if a
field rejects the text, trim from the bottom up — the items are ordered so the
most behavior-changing instructions come first after the opening check.

## What to expect (honest limits)

- This **mitigates** trained-in sycophancy; it cannot remove it. The training
  pressure is still there underneath.
- Effectiveness varies sharply by model and degrades over long conversations
  as the instructions recede into distant context.
- On small or old models, expect partial compliance at best. Personalization
  text is appended after the provider's own system prompt, and weaker models
  weight user-level instructions weakly. The framework helps; it does not
  equalize models.
- Side effects are possible: a model trying hard to "not agree" can become
  contrarian or hedge-prone. If that happens, remove lines rather than adding
  counter-instructions.

## Maintenance principle

As models improve, behaviors this framework demands become defaults, and the
corresponding lines stop earning their tokens. The maintenance discipline is
**pruning, not growing**: when a new model ships, re-test and cut what it now
does unprompted. A framework that only ever grows is accumulating decoration.

## Roadmap

Planned, in rough order:

1. **Tier 2 — revised full framework.** A comprehensive version for contexts
   without size limits (Projects, `CLAUDE.md`, API system prompts), built from
   [ORIGINAL-FRAMEWORK.md](ORIGINAL-FRAMEWORK.md) with its known gaps fixed:
   an explicit sycophancy-resistance section, an evaluation/critique mode, a
   "when to show your work" rule, and a sharpened sense-making lens.
2. **Probe set (`PROBES.md`).** A dozen fixed scenarios — push back on a
   correct answer, submit mediocre work for review, ask a loaded question,
   request a summary of a subtly wrong source — each with notes on what
   sycophantic failure and honest success look like. Runnable by hand in ten
   minutes; this is what makes the pruning discipline above testable rather
   than aspirational.
3. **Per-model notes.** Observed compliance differences across models and
   versions, fed by the probe set.
4. **Possibly, much later: a lightweight automated eval.** Deliberately out of
   scope for now — grading sycophancy with an LLM judge means asking a
   preference-trained model to detect the behavior preference training
   instilled, and a human can grade twelve probes faster than that problem can
   be solved. For rigorous measurement, use the published research benchmarks;
   this repo's probes only test the framework's marginal effect.

## Provenance

Derived from a knowledge quality framework originally written by
**Dr Simon Blyth**, Senior Lecturer in Marketing, University of Bristol
Business School, and subsequently adapted and extended for use as LLM
personalization. The original three-lens structure (accuracy, interpretation,
sense-making) and the contestability × stakes depth-scaling are his; the
sycophancy focus and the Tier 1 distillation came later.

## License

[CC BY 4.0](LICENSE) (Creative Commons Attribution 4.0 International). Use,
adapt, and redistribute freely — including commercially — as long as you keep
the attribution, which for this work means crediting Dr Simon Blyth's original
framework and this repository.

## Contributing

Suggestions welcome, with one bar to clear: a proposed addition should name
the default model behavior it changes, ideally with a probe that demonstrates
it. "This would also be good for the model to know" does not clear the bar —
see the design principle above.

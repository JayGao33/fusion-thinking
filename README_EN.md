# Fusion Thinking · Five-Perspective Collision Brainstorm

> Brings 5 different perspectives to a single, concrete question you're stuck on, and collides them for you in one shot: **perspective breakdown → conflict map → synthesis briefing → peer-review self-check**.
> Copyright (c) 2026 Bangbang fusion · MIT License.
> 中文版: [README.md](README.md)

## What it is

A blind-spot finder. You hand it a dilemma (quit my job and go indie? take the overseas offer? build this feature?), it summons the 5 personas most worth hearing from, lets them clash, then compresses the collision into a briefing you can read in 60 seconds — showing angles you would never have thought of on your own.

## When to trigger

Just say any of these; no need to name the skill:

- Brainstorm this / think it out loud
- Give me another angle / look at it differently
- From multiple perspectives
- Play devil's advocate / argue the opposite for me
- I'm torn between … / help me weigh this decision

To get another set on the same topic, say "another round / keep going".

### Example

> Give me another angle: should I quit my job and go indie?

## Fit / Not fit

| Fit | Not fit |
|:--|:--|
| Weighing a decision / whether to do X | Factual lookup with one right answer |
| Finding an angle you hadn't considered | Problems with a standard solution ("perspectives ≠ answers") |
| Stress-testing someone's plan | Conclusions that need legal / medical / financial backing |
| Pre-mortem before a decision | Executable work like debugging or writing code |

## What you get (four steps, one shot)

1. **Perspective breakdown**: dynamically picks the 5 personas most relevant AND least overlapping for your question, each with a core stance / strongest evidence / one thing only they'd say; ends with an optional hook "reply 'swap' to change an angle".
2. **Conflict map**: a conflict-matrix table (who clashes with whom, whose evidence is harder) + the one question that would resolve it + what everyone agrees on + the collective blind spot.
3. **Synthesis briefing**: a 60-sec summary / findings ranked by reliability / a hidden link only visible when all five are combined / one action step / a frontier question / the one collective blind spot / the single most valuable question.
4. **Peer-review self-check**: scores each finding 1–10 with a reason / names the shakiest conclusion / flags which perspective dominated / asks whether a 6th would change the result.

Output always leads with a **three-line quick view**, then the full version. Trivial topics (like "what's for lunch?") automatically drop to a lightweight pass and don't waste tokens.

## How it works

- **Relevance + separation**: all five share one center (the crux) but stay non-overlapping, like the tips of a star.
- **Dynamic persona selection**: no fixed cast (practitioner / scholar / skeptic / economist / historian are only a pool); it picks the 5 worth hearing for *this* problem.
- **Conditional devil's advocate**: if all five drift to the same conclusion (a manufactured consensus), it inserts a contrarian and re-picks; if real opposition already exists, no extra one is forced.
- **Perspective can be vetoed**: each round leaves a "reply 'swap'" hook, so you stay a second brain.

## Honest limits

- This is a **heuristic, not an algorithm**. It works on "make them different + add a contrarian when consensus forms", with no mechanical guarantee.
- **One model cutting multiple angles can homogenize**: all five come from the same model, and on some problems they can collapse into synonyms. This is a known, admitted limitation, not a hidden one.
- It finds angles you hadn't considered; it **never decides for you**.

## FAQ

**What shouldn't I use it for?**
Factual lookups with one right answer, problems with a standard solution, anything needing legal / medical / financial backing, or debugging and coding. "Perspectives" ≠ "answers".

**Why did this feel generic last time?**
The vaguer the question and the thinner the context, the more generic the output. Give it one concrete line (e.g. "I'm stuck between A and B, mostly over money") and it gets much sharper.

**Can the five angles end up saying the same thing?**
Yes, especially with thin context. If it feels repetitive, reply "swap" and it will re-pick; homogenization is a known weakness here.

**Will it decide for me?**
No. It surfaces angles you didn't see; the final call is always yours.

### Full walkthrough (condensed)

A real output's skeleton:

```
> Give me another angle: should I quit my job to go indie?

Quick view: crux = control vs financial safety + the five persona names + one key takeaway
Step 1 · 5 personas: indie founder / startup researcher / contrarian / financial planner / career historian (ends: reply "swap" to change an angle)
Step 2 · Conflict map: matrix (①vs③ success cases vs survivor bias…) | resolving question: how many months of runway? | consensus: the risk is income, not ability | blind spot: nobody asked "is quitting the only way in"
Step 3 · Briefing: 60-sec summary / findings table / hidden link / action / frontier question / blind spot / most valuable question
Step 4 · Self-check: scored with reasons / shakiest claim / dominant angle / add a 6th? / reviewer score
```

## Compatibility

- Single self-contained `SKILL.md`; zero dependencies, no network, no extra files produced.
- Follows the language of your input (Chinese in → Chinese out, English in → English out).
- Passed release testing: no P0/P1, token efficiency good.

## License

**MIT License.** Free to use, modify, distribute (including commercially); just keep the copyright notice and license text.
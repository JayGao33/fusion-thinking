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

1. **Perspective breakdown**: dynamically picks the 5 personas most relevant AND least overlapping for your question, each with one **stance line** (who it serves × the yardstick it judges by), then a core stance / strongest evidence / one thing only they'd say; ends with an optional hook "reply 'swap' to change an angle, or 'custom' to pick your own five".
2. **Conflict map**: a conflict-matrix table (who clashes with whom, whose evidence is harder) + the one question that would resolve it + what everyone agrees on + the collective blind spot.
3. **Synthesis briefing**: a 60-sec summary / findings ranked by reliability / a hidden link only visible when all five are combined / one action step / a frontier question / the one collective blind spot / the single most valuable question.
4. **Peer-review self-check**: scores each finding 1–10 with a reason / names the shakiest conclusion / flags which perspective dominated / asks whether a 6th would change the result.

Output always leads with a **three-line quick view**, then the full version. Trivial topics (like "what's for lunch?") automatically drop to a lightweight pass and don't waste tokens.

## How it works

- **Relevance + separation**: all five share one center (the crux) but stay non-overlapping, like the tips of a star.
- **Dynamic persona selection**: no fixed cast (practitioner / scholar / skeptic / economist / historian are only a pool); it picks the 5 worth hearing for *this* problem.
- **Conditional devil's advocate**: if all five drift to the same conclusion (a manufactured consensus), it inserts a contrarian and re-picks; if real opposition already exists, no extra one is forced.
- **Perspective can be vetoed**: each round leaves a "reply 'swap'" hook, so you stay a second brain.
- **Stance axis (anti-collapse)**: every persona is forced to declare one line — "I represent X and judge by standard Y". The five stances must not be substantively identical. This stops different professionals from collapsing into one "how would the audience see it" voice — an editor holds credibility, a copywriter holds conversion, instead of both just saying "make it read better".
- **You can also define the five** by replying "custom": give each persona a name + who it serves + its yardstick. The skill still runs the stance check for you, and auto-fills any missing yardstick for confirmation — no style questions, since style follows from stance.

## Honest limits

- This is a **heuristic, not an algorithm**. It works on "make them different + add a contrarian when consensus forms", with no mechanical guarantee.
- **One model cutting multiple angles can homogenize**: all five come from the same model, and on some problems they can collapse into synonyms. Not cured, but softened by the stance axis — each persona must declare what it serves, so different professions each hold their own yardstick instead of drifting to "how the viewer would read it". A known, admitted limitation, not a hidden one.
- It finds angles you hadn't considered; it **never decides for you**.

## Tips

- **Best way to frame the question**: one concrete line naming the pain + key context ("stuck between A and B, mostly over money") beats a wall of text; if it's messy, distil it to the tightest version first.
- **Most valuable when**: weighing a decision, finding blind spots, pre-morteming a choice, poking holes in someone's plan. Don't feed it factual lookups, standard-answer problems, or anything needing legal/medical/financial backing.
- **If angles feel repetitive**: reply "swap"; or "custom" to define your own five (name + who each serves + its yardstick).
- **To go deeper**: follow up with one narrow line ("expand on #2") instead of dumping everything at once.

## FAQ

**What shouldn't I use it for?**
Factual lookups with one right answer, problems with a standard solution, anything needing legal / medical / financial backing, or debugging and coding. "Perspectives" ≠ "answers".

**Why did this feel generic last time?**
The vaguer the question and the thinner the context, the more generic the output. Give it one concrete line (e.g. "I'm stuck between A and B, mostly over money") and it gets much sharper.

**Can the five angles end up saying the same thing?**
Yes, especially with thin context. If it feels repetitive, reply "swap" and it will re-pick; homogenization is a known weakness here.

**Will it decide for me?**
No. It surfaces angles you didn't see; the final call is always yours.

**What if my input is messy or self-contradictory?**
It asks one clarifying question; if that never resolves, it runs a pass on the most reasonable assumption and labels it up front — "I assumed X; reply 'correct' if wrong" — so you get something you can edit instead of a constant "I need more info".

**The five angles still feel alike?**
Thin context breeds repetition. Reply "swap" to re-pick, or "custom" to define your own five (name + who it serves + yardstick); the skill still checks that the stances don't substantively overlap.

### Full walkthrough (condensed)

A real output's skeleton:

```
> Give me another angle: should I quit my job to go indie?

Quick view: crux = control vs financial safety + the five persona names + one key takeaway
Step 1 · 5 personas, each with a stance line (serves × yardstick): indie founder (product viability) / startup researcher (capital return) / contrarian / financial planner (household cashflow) / career historian (precedents) — ends: reply "swap" to change an angle, "custom" to pick your own five
Step 2 · Conflict map: matrix (①vs③ success cases vs survivor bias…, conflicts framed as yardsticks clashing) | resolving question: how many months of runway? | consensus: the risk is income, not ability | blind spot: nobody asked "is quitting the only way in"
Step 3 · Briefing: 60-sec summary / findings table / hidden link / action / frontier question / blind spot / most valuable question
Step 4 · Self-check: scored with reasons / shakiest claim / dominant angle / add a 6th? / an intentional outsider probing the shared premise (its stance: serves the framework itself; it must not reuse a recent archetype and picks the coordinate farthest from this topic's shared premise) / reviewer score
```

## Compatibility

- Single self-contained `SKILL.md`; zero dependencies, no network, no extra files; Chinese prose style is built into the "Output style" section, fully self-contained with no out-of-package dependency.
- Follows the language of your input (Chinese in → Chinese out, English in → English out).
- Passed release testing (standard + extended): no P0/P1/P2, token efficiency good.

## License

**MIT License.** Free to use, modify, distribute (including commercially); just keep the copyright notice and license text.
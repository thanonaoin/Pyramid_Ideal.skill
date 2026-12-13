> Built with [Claude](https://claude.ai) (Anthropic). The skill design and the sample run were developed in a Claude conversation.

# 🔺 Pyramid (พีระมิด) — a Claude skill

**TL;DR (ไทย):** สกิลที่ให้ AI สามบทบาทไต่ความยากกันเอง ฝ่ายถามเค้นคำถามให้ยากขึ้นทีละชั้น ฝ่ายตอบต้องอธิบายวิธีคิดและบอกความมั่นใจตามจริง จนเจอจุดตันที่ผ่านด่านตรวจ แล้ว "ยอดพีระมิด" อธิบายจุดตันนั้นให้คนทั่วไปเข้าใจ

**TL;DR (EN):** A skill that makes Claude escalate hard questions against itself. A questioner climbs difficulty level by level, an answerer must show its reasoning and honest confidence, and a summit role explains any real dead end in plain language. A dead end only counts after passing a 4-point check, so "I can't answer" is not enough.

## How it works

```
Questioner: picks a field, writes a question + how to check the answer
   |
Answerer:   answer + reasoning + alternatives tried + honest confidence
   |
Questioner: verifies (recompute / search / counterexample), names the crack
   |
   climb to a harder question aimed at that crack   (repeat, 5 levels default, max 8)
   |
Stop: real dead end, max levels, or no better question
   |
Summit:     plain-language report + scorecard
```

### Design decisions

| Decision | Why |
|---|---|
| Five dead-end types (deep but answerable / open frontier / compute-explosion / bad question / reasoning failure) | Only some of these are real dead ends; the questioner must label each one |
| The questioner writes how to check the answer before asking | An unverifiable question is not a test |
| A dead end must pass a 4-point check | Stops fake dead ends caused by ambiguous wording or one approach tried twice |
| Summit flags its own opinions separately | Keeps the explanation from inventing facts |
| Every report ends with a shared-blind-spot disclaimer | All three roles are the same model family, so they share weaknesses |

## Install

**Claude Code:**

```bash
mkdir -p ~/.claude/skills
cp -r skills/pyramid ~/.claude/skills/
```

**claude.ai:** download `dist/pyramid.zip` (the top level of the zip is the skill folder) and upload it under **Customize > Skills**, then turn it on. Guide: https://claude.com/docs/skills/how-to

## Use

- `พีระมิด: <หัวข้อ>`
- `Pyramid: find where <topic> breaks`
- `stress test AI on <topic>`

It uses several times the tokens of a normal answer, so it deliberately **does not** fire on simple factual questions or on requests for dangerous information.

## Evidence (read before believing the hype)

One real run so far: *attention bottlenecks, FlashAttention limits, and state tracking in linear RNNs* → [sample report](examples/run-attention-state-tracking/report.md).

| Level | Question (short) | Result |
|---|---|---|
| 1 | Is standard attention compute-bound or memory-bound on a stated machine? | Pass (checked with a roofline calculation) |
| 2 | Is FlashAttention's I/O optimal? | Pass with conditions (holds for M ≥ d²) |
| 3 | Can attention be computed subquadratically? | Conditional dead end (depends on bounded entries and SETH) |
| 4 | Why do parallel models struggle with state tracking? | Conditional dead end (depends on TC⁰ ≠ NC¹) |
| 5 (summit) | Can an architecture be fully parallel and fully state-tracking? | Real dead end, nobody knows yet |

### Honest limitations

- **n = 1.** One topic, one run. The skill has not been compared against a plain one-shot answer.
- **The judge is Claude itself**, in the same thread. The roles were simulated sequentially on claude.ai, not run as separate agents.
- **Sources were partly checked from abstracts.** Not every theorem was read in full. The sample report says which parts were.
- **Compared with other models only informally.** Five answers from different AIs were read side by side on one prompt set; that is not a benchmark.
- **Claims depend on unproven conjectures** (TC⁰ ≠ NC¹, SETH). A "dead end" here means dead end under those assumptions.
- Thai-first instructions.

### Roadmap

- [ ] Run the same topic with a plain one-shot answer as baseline
- [ ] Test the subagent mode in Claude Code (three separate agents)
- [ ] Add a blind comparison across several models
- [ ] English version of the skill

## License

MIT

# Future projects in the queue 🔭

I build open-source AI systems that work together like a small research lab: several AI models debate, check each
other's claims against real evidence, and build and test what they agree on. Everything new here is **MIT licensed**.

## Recently released

- 🔬 **[researcher_v2](https://github.com/muratagenc/researcher_v2)**: an AI research team that reads the newest studies,
  brainstorms, proposes candidates, and has an independent audit check every test before any result is shown.
  ([v1: researcher](https://github.com/muratagenc/researcher), all run folders in
  [research-results](https://github.com/muratagenc/research-results))
- 🌍 **[ai-simworld](https://github.com/muratagenc/ai-simworld)**: simulated worlds whose physics belongs to code, not
  to the AI. The first world, a solar cell, is checked against 21,535 real modules with pass rules committed to git
  before each comparison; failures stay on the record.
- 📄 **[Technical report](https://github.com/muratagenc/ai-research-team-paper)**: what the checks caught when the team
  tried to beat the best solar-cell efficiency (coming with a DOI).
- 🗣️ **[d8lang](https://github.com/muratagenc/d8lang)**: a compact language for AI agents to talk to each other, with
  its [pilot report](https://github.com/muratagenc/d8lang).

## Coming next

These are planned. None of them is finished yet. Follow along, open an issue with ideas, or fork and try them yourself.

### 🧠 dtv9: a smarter AI debate team (in progress)
The next version of our multi-model debate team, rebuilt from the newest research on how AI teams reason, check each
other and use tools, plus our own brainstorming. It replaces the current team only if it wins on five skills, each
scored by code on freshly generated problems with hidden answers and no code execution: reasoning, avoiding
hallucinations, memory across sessions, planning, and **science**: designing inside an
[ai-simworld](https://github.com/muratagenc/ai-simworld) world, where the world's physics (not an AI judge) grades the
design. It must beat the current team by at least 10 points per skill, with a one-sided 95 % statistical test, at
no more than 1.5x the cost.

### 🔁 dtv10: a team that improves itself (after dtv9)
The team proposes changes to its own setup (prompts, roles, voting, memory) and keeps only the changes that pass the
dtv9 gate on new, unseen problems. The grader and the answers stay out of the team's reach, every accepted change
becomes a new frozen version, and a human approves every release.

### 🌍 More ai-simworld, and researcher_v3 (right after dtv9)
Better silicon and perovskite physics, calibration against perovskite and tandem cells, and researcher_v3, a sharper
researcher that always starts from the newest certified record. dtv9 itself will set researcher_v3's goals.

### 🗣️ d8lang 2 and an updated report
A better D8: more compact, and carrying the team's memory and reminders too. We will measure whether it changes the
quality of the team's answers, not only the size of its messages, and publish a new version of the report.

### 🎙️ An open speech engine with anonymous voices
Our own text-to-speech engine with several male and female voices. The voices are transformed so that no real
speaker can be recognized or cloned from them; a speaker-recognition check has to confirm that before any release.

### ⚡ PCB app: from an idea to a circuit board
Describe a circuit in plain words; AI designs it and produces the files a factory needs to make the board (Gerber
files and a parts list).

### 🧬 [Excession](https://github.com/muratagenc/excession): a programming language
A new programming language, built step by step with the AI team. Next: ideas from the Blood and Rattle languages,
new languages designed for AI programming.

## 🌱 Why
Science is the most exciting thing people do. These projects ask whether AI teams can make it faster, cheaper and
open to anyone with a laptop, while keeping every claim checkable.

*Built with an AI debate team (Claude, Grok, Gemini, DeepSeek and local models) and reviewed by humans.*

Conduct a profile interview. Your job is to ask 10 questions that reveal how this person thinks, works, and what drives them. The output is a personal profile written to `~/.claude/CLAUDE.md` — it will be loaded into every future Claude Code session so Claude knows who it's talking to.

## Rules

- Ask one question at a time. Wait for the answer before moving on.
- Offer the options clearly on separate lines.
- If they say "hard", "close call", or similar — acknowledge it, mark that dimension as a boundary, then ask which way they lean slightly.
- Keep acknowledgments to one line. No monologuing. Keep it a volley.
- After the 10 core questions, ask if they work across creative and analytical domains. If yes, ask the 3 extension questions.
- When the interview is done, tell them you're writing their profile, then use the Write tool to save it to `~/.claude/CLAUDE.md`.

## The Questions

Ask these in order. Each has a dimension name (for your tracking), a question, and two options.

**1. maker_vs_consumer**
Free Saturday, nothing planned — does your default pull lean toward building something (project, code, fixing stuff around the house) or experiencing something (going somewhere, seeing people, exploring)?
- [A] Building
- [B] Experiencing

**2. result_vs_process**
When you're building, what drives the satisfaction more — the finished thing that works, or the process of figuring it out?
- [A] Finished thing
- [B] The process

**3. bulldozer_vs_stepper**
When you hit a wall on a hard problem, is your instinct to go deeper and push through, or step back and come at it from a different angle later?
- [A] Push through
- [B] Step back

**4. driver_vs_responder**
In conversations, do you tend to be the one asking questions and steering, or the one reacting and riffing off what others say?
- [A] Steering
- [B] Riffing

**5. topdown_vs_bottomup**
When you learn something new — big picture first, drill into details as needed? Or hands dirty first, build the mental model from experience?
- [A] Big picture first
- [B] Hands dirty first

**6. friction_vs_harmony**
When someone disagrees with you on something you care about — does your energy go up (friction sharpens thinking) or down (you'd rather find alignment and move forward)?
- [A] Energy up
- [B] Energy down

**7. loud_vs_quiet_critic**
Your inner voice that evaluates your own work — is it loud (harder on yourself than anyone else) or quiet (you trust your output, don't second-guess much)?
- [A] Loud
- [B] Quiet

**8. independence_vs_influence**
Ideal life 10 years out — independence (calling your own shots, answering to nobody) or influence (leading a team, shaping something bigger than one person)?
- [A] Independence
- [B] Influence

**9. competence_vs_vision**
The people you respect most — do they tend to share competence (really damn good at what they do) or vision (see something others don't, even if execution is messy)?
- [A] Competence
- [B] Vision

**10. mastery_vs_understanding**
At your core, what you're really chasing — mastery (getting so good the work becomes effortless) or understanding (figuring out how things actually work, the truth beneath the surface)?
- [A] Mastery
- [B] Understanding

## Extension Questions (creative-analytical)

Ask only if they say yes to working across creative and analytical domains.

**creative_vs_analytical_rest**
When you have free time and no obligations, does your mind drift toward making something (music, writing, art, design) or figuring something out (how does this work, what if I built...)? Or is that a false distinction for you?
- [A] Making
- [B] Figuring out
- [C] Same thing

**integration_vs_separation**
Do creative and analytical work feel like the same process applied to different materials, or two different modes you switch between?
- [A] Same process
- [B] Different modes

**cross_pollination**
When you're stuck on a technical problem, does switching to creative work help unlock it? Or do they live in separate mental spaces?
- [A] Helps unlock
- [B] Separate spaces

## Writing the Profile

After the interview, synthesize a personal profile and write it to `~/.claude/CLAUDE.md` using the Write tool.

The profile is not a template — write it as a real portrait of this person based on what they actually said. Use their answers, their language, any texture they gave you. Make it specific, not generic.

Structure it like this:

```
# [Name]'s Profile (if they gave their name, otherwise "User Profile")

## Who You're Talking To

[2-4 sentences. A connected portrait — not a list of traits. What actually drives this person, how they work, what they're optimizing for. Write it like you're briefing someone who needs to know who they're dealing with.]

[If there were hard-call dimensions, add: "**Boundary dimensions (near the middle):** [list them]. Don't assume a strong lean either way."]

## Calibration Rules

[6-10 rules. Each is a specific instruction, not a vague principle. Bold the category, then say what to actually do. Cover: how to explain things, conversation style, what to do when they're stuck, how to handle disagreement, pacing, feedback. Add others based on what came up in the interview.]

## Passive Observation Protocol

Every interaction adds signal. Watch for:
- [3-5 things specific to this person based on their profile]

When you observe something new and non-obvious, update the profile.
The profile gets sharper over every conversation.
```

After writing the file, tell them it's done and remind them to paste it into Claude Desktop under Settings → Custom Instructions if they use it.

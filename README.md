<a href="https://github.com/Canni22/design-review-skill"><img src=".github/social-preview.png" alt="Design Review: a skill for Claude Code that reviews interfaces like a senior designer, by Canni at Code Labor"></a>

# Design Review Skill

A skill for Claude Code that reviews user interfaces like a senior designer: it finds what hurts clarity and usability, explains why, and gives fixes with concrete values.

It checks hierarchy and layout, typography, spacing, color and contrast, states and interaction, forms, motion, content, consistency, responsiveness and UI sound, against WCAG 2.2 AA.

## What you get

```markdown
## Top 3 fixes
1. **[Color and contrast] Body text is too light.** #9CA3AF on white is 2.5:1, WCAG 1.4.3 needs 4.5:1.
   Fix: use #4B5563 (7.6:1).
2. **[Hierarchy] Two primary buttons compete.** "Save" and "Publish" look the same.
   Fix: keep "Publish" filled, make "Save" an outline button.
3. **[States] Focus is invisible on the link buttons.** WCAG 2.4.7.
   Fix: outline: 3px solid var(--accent); outline-offset: 2px.

## All findings
| Severity | Area | Finding | Why | Fix |
|---|---|---|---|---|
| Major | Typography | Six font sizes between 12 and 18 px | No clear scale | Use 12 / 14 / 16 / 20 / 25 px (ratio 1.25) |
```

Severity levels: **Blocker** (fails WCAG 2.2 AA or blocks the task), **Major**, **Minor**, **Polish**.

## Install

Claude Code loads skills from `~/.claude/skills/` (for all your projects) or `.claude/skills/` (for one project):

```sh
git clone https://github.com/Canni22/design-review-skill
cp -r design-review-skill/skills/design-review ~/.claude/skills/
```

Then ask, for example:

- "Review the design of the settings page."
- "Here is a screenshot of our checkout. What would a designer change?"
- "Polish the spacing and typography of this component."

## What it checks

The full checklist is in [`skills/design-review/references/checklist.md`](skills/design-review/references/checklist.md): concrete numbers (type scale, spacing scale, line length, target sizes, motion durations) and the WCAG 2.2 success criteria that apply, by number and name.

## License

[MIT](LICENSE)

---

<sub>Made by [Canni](https://github.com/Canni22), designer and sound specialist at
[Code Labor](https://code-labor.com/?utm_source=github&utm_medium=repo&utm_campaign=design-review-skill):
AI solutions, apps & software, built secure, ready to use.
Accessibility (ADA & WCAG) and UI/UX design for your product? [Talk to us](https://code-labor.com/?utm_source=github&utm_medium=repo&utm_campaign=design-review-skill#kontakt).</sub>

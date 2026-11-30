---
name: design-review
description: Review a user interface like a senior designer and return prioritized fixes with concrete values. Covers hierarchy and layout, typography, spacing, color and contrast, states and interaction, forms, motion, content, consistency, responsiveness and UI sound, checked against WCAG 2.2 AA. Use when the user asks to review, critique, polish or "make it look better", or shares a screenshot, a page, a component or UI code and wants design feedback.
---

# Design review

Review the interface the way an experienced graphic and UI designer would: find what hurts clarity and usability first, explain why in one line, and give a fix with concrete values that can be applied right away.

## 1. Get the context

Before judging, know what you are looking at. Ask only if it is not clear from the request or the files:

- What is it (screen, component, page, app) and who uses it?
- Platform: web, iOS, Android, desktop. Use that platform's conventions.
- Is there a brand or design system (tokens, Tailwind config, theme file)? Respect it: fix within the system instead of inventing a new one.

## 2. Look at the real thing

- **Screenshot or image:** read it carefully. Contrast values from a screenshot are estimates: say so.
- **Code:** read the components and the styles they use (CSS, Tailwind classes, theme tokens). Compute contrast from the actual color values.
- **Running app:** if you can open or screenshot it, do it, at desktop width and at 320 to 390 px.

## 3. Check in this order

Work through the checks in [references/checklist.md](references/checklist.md). The order matters: problems higher up usually cause the ones lower down.

1. Hierarchy and layout
2. Typography
3. Spacing and alignment
4. Color and contrast
5. States and interaction
6. Forms
7. Motion
8. Content and microcopy
9. Consistency
10. Responsiveness and zoom
11. Sound (only if the interface uses sound)

## 4. Report

Use this structure:

```markdown
## Summary
Two or three sentences: what works, the biggest problem, the overall direction.

## Top 3 fixes
1. **[Area] What to change.** Why it matters. Fix: concrete values or code.
2. …
3. …

## All findings
| Severity | Area | Finding | Why | Fix |
|---|---|---|---|---|
| Blocker | Color and contrast | Body text #9CA3AF on #FFFFFF is 2.5:1 | WCAG 1.4.3 needs 4.5:1 | Use #4B5563 (7.6:1) |

## What's working
Short list, so it is clear what to keep.
```

Severity:

- **Blocker:** fails WCAG 2.2 AA or stops people from completing the task
- **Major:** clearly hurts clarity, trust or usability
- **Minor:** noticeable inconsistency or friction
- **Polish:** refinement for a more professional result

## Rules

- **Be concrete.** Name the element, the current value and the target value: "Button label 13 px → 16 px", not "make text bigger".
- **Prioritize.** Ten precise findings beat forty vague ones. Put the highest impact first.
- **Explain with one principle or criterion each.** Cite WCAG success criteria by number and name only when they really apply.
- **Fix inside the system.** Prefer existing tokens, scales and components. Suggest a new token only if the system lacks one.
- **Don't redesign the brand** unless asked. Colors and type that fail contrast get the closest compliant variant, not a new palette.
- **Mark assumptions.** If something cannot be verified (contrast from a compressed screenshot, hover states in a static image), say so.
- **Don't invent problems.** If an area is fine, say it is fine.
- **When asked to apply fixes,** change the code directly, keep the diff small, and list what changed.

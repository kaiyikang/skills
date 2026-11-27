---
name: create-anki-card
description: Create German Anki cards from a source sentence and selected expressions, with a short B1–B2 front, a dictionary form, a de-identified example, and a Chinese memory cue. Use when the user asks for these cards or invokes /create-anki-card.
---

# Create German Anki cards

Take a German source sentence and one or more expressions the user wants to learn. Use the sentence to identify each expression's intended meaning. Ask briefly for missing input only when the sentence or targets cannot be inferred from the conversation.

Create one card per selected expression, in input order. Keep selected collocations and chunks together, including selected modifiers such as `vorerst` in `vorerst weggelassen`.

Each card has four paragraphs in this order:

1. **Front:** One short, natural B1–B2 sentence in German. Express the same idea as the back example in simpler language. The target expression may appear on the front.
2. **Dictionary form:** Put the expression in its standard form for the intended sense. Use infinitives for verbs, retain required reflexive pronouns and prepositions, and show argument patterns and case where useful. Add the full Perfekt in parentheses for every verb, including regular verbs (e.g. `hat eingeordnet`, `ist angekommen`).
3. **Back example:** One short, memorable sentence in everyday German that uses the target in its intended sense. Borrow the type of situation from the source and replace identifying details such as names, employers, projects, and products with ordinary equivalents. Keep the actor, action, and relevant qualifiers consistent between front and back. Bold the target expression in the back example. For a separable verb whose parts are split, bold each part separately.
4. **Chinese memory cue:** One short line in simplified Chinese. Give the meaning used here and, where helpful, connect it to an image or a familiar meaning with `→`.

Output the four paragraphs as Markdown with exactly one blank line between them. Omit field labels, bullets, headings, and code fences. For multiple cards, put a Markdown horizontal rule between cards.

## Example card

Ich weiß noch nicht, in welche Kategorie diese Anfrage gehört.

etw. einordnen (hat eingeordnet)

Ich weiß noch nicht, wie wir diese Anfrage **einordnen** sollen.

归类 → 看这件事该放进哪一类

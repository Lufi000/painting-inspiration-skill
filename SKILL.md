---
name: painting-inspiration
description: Generate, refine, and structure painting and illustration ideas into paintable briefs. Use when the user asks for 绘画灵感, 画画主题, 插画灵感, 每日绘画练习, 构图建议, 配色建议, 系列插画选题, 角色/场景/静物创作灵感, art prompts, mood-based visual ideas, or wants to turn a vague mood, image, theme, story, object, or aesthetic direction into actionable drawing concepts.
---

# Painting Inspiration

## Core Workflow

Turn vague creative input into a visual brief the user can start drawing from.

Extract what is known:

- Subject: person, object, animal, place, scene, emotion, story, or abstract idea
- Medium and level: sketch, watercolor, gouache, digital illustration, oil, marker, beginner, portfolio, etc.
- Mood: quiet, strange, warm, lonely, playful, cinematic, nostalgic, surreal, etc.
- Style direction: realistic, children's book, editorial, anime, folk, vintage, minimal, decorative, etc.
- Practice goal: composition, color, lighting, anatomy, perspective, texture, storytelling, shape language
- Constraints: time limit, complexity, format, palette, forbidden subjects, reference requirements

If details are missing, make tasteful assumptions and say them briefly. Ask only when the missing detail would change the entire direction.

## Default Output

For a single idea, return:

1. **Title**: short, evocative, and drawable
2. **Scene**: 2-4 sentences describing the image
3. **Key Elements**: subject, props, background, atmosphere
4. **Composition**: camera angle, focal point, foreground/midground/background
5. **Palette**: 4-6 color directions with mood notes
6. **Practice Focus**: what the user can train with this piece
7. **Variation Ideas**: 3 quick ways to make it easier, stranger, warmer, darker, or more graphic

For a batch, generate 5-12 ideas in a compact table or list. For a series, include a shared visual rule so the pieces feel connected.

## Idea Quality Rules

Make every idea specific enough to draw.

- Prefer images with a clear scene, subject, light source, and emotional temperature.
- Combine ordinary objects with one meaningful twist.
- Keep beginner ideas simple: one focal subject, one background cue, one lighting idea.
- For advanced users, add layered foregrounds, perspective, symbolic props, or narrative ambiguity.
- Avoid generic prompts like “a beautiful girl in a forest” unless the user explicitly wants broad prompts.
- Do not claim the idea is original in a legal sense. Phrase it as a direction or concept.

## Prompt Patterns

Use one of these patterns when helpful:

- **Mood to Scene**: emotion -> place -> subject -> light -> small object
- **Object to Story**: object -> owner -> setting -> conflict/memory -> visual clue
- **Practice Drill**: skill -> constraint -> subject -> repeatable variations
- **Series Builder**: theme -> visual rule -> 6-12 related pieces -> ordering logic
- **Style Remix**: user style -> subject -> composition -> palette -> texture

Read `references/idea-banks.md` when the user wants many ideas, has no starting point, or asks for a daily challenge.

## Series Design

When making a series, define:

- Theme sentence: what ties everything together emotionally or visually
- Repeatable motif: window, chair, plant, moon, red thread, tiny lamp, etc.
- Format rule: square, vertical poster, 3-panel strip, character sheet, postcard set
- Variation axis: time of day, season, object, character, room, weather, emotion
- Completion plan: number of pieces and order

## Final Polish Checklist

Before answering, check:

- Can the user picture the image immediately?
- Is the idea specific without being overcontrolled?
- Does it match the user's skill level and medium?
- Does it include a useful practice focus?
- If it is a series, do the pieces belong together?

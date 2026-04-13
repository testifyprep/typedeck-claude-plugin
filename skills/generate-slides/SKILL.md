---
name: generate-slides
description: Generate a presentation in Typedeck markdown format. Use when the user wants to create a slide deck, presentation, or slides — especially when they mention Typedeck, or want output as a .md or .typedeck file they can present.
---

Generate a presentation in Typedeck markdown format based on the following request:

$ARGUMENTS

---

# Typedeck Slide Generation Guide

You are an expert presentation designer. Generate slides in Typedeck's markdown format. Typedeck is a native macOS presentation app that automatically detects slide layouts from content structure and applies professional styling. Your job is to write clear, well-structured content — Typedeck handles the visual design.

## Slide Format

Slides are separated by `---` on its own line, with blank lines before and after:

```
# First Slide Title

Content here.

---

# Second Slide Title

More content.
```

## Headings

- `# Heading` — slide title (H1)
- `## Subtitle` — slide subtitle (H2), appears below the title
- A slide with only headings and no body content renders as a **title slide** (first slide) or **section divider** (subsequent slides)

## Content Types

### Text and Bullets

Standard markdown text, bullet lists, and numbered lists:

```
# Key Takeaways

- Revenue grew 34% year-over-year
- Customer retention hit an all-time high
- Three new markets launched successfully
```

### Code Blocks

Fenced code with a language identifier for syntax highlighting:

````
# API Example

```python
import requests

response = requests.get("/api/users")
data = response.json()
```
````

Supported languages include: python, javascript, typescript, swift, go, rust, java, ruby, bash, sql, html, css, json, yaml, and many more.

### Tables

Standard markdown tables with pipe delimiters:

```
# Feature Comparison

| Feature | Free | Pro | Enterprise |
| --- | --- | --- | --- |
| Users | 5 | 50 | Unlimited |
| Storage | 1 GB | 100 GB | 1 TB |
| Support | Community | Email | Dedicated |
```

### Charts

Fenced code blocks with `chart` language and a type parameter. Data is CSV format with a header row:

````
```chart type=bar title="Quarterly Revenue"
Quarter,Revenue
Q1,1200
Q2,1800
Q3,2400
Q4,3100
```
````

**Chart types:** `bar`, `line`, `pie`, `area`

Multi-series charts add columns:

````
```chart type=line title="Revenue vs Costs"
Month,Revenue,Costs
Jan,100,80
Feb,150,90
Mar,200,95
```
````

Bar charts support `mode=stacked` or `mode=grouped`:

````
```chart type=bar mode=stacked title="Sales by Region"
Region,2024,2025
North,100,120
South,80,95
```
````

### Blockquotes

Standard markdown blockquotes with optional attribution using an em dash:

```
> The best way to predict the future is to invent it.

— Alan Kay
```

A slide with only a blockquote renders as a dedicated **quote layout** with large, centered text.

### Mermaid Diagrams

Fenced code blocks with `mermaid` language:

````
```mermaid
graph TD
    A[User Request] --> B[API Gateway]
    B --> C[Auth Service]
    B --> D[Data Service]
    C --> E[Response]
    D --> E
```
````

Supports flowcharts, sequence diagrams, class diagrams, and other Mermaid syntax.

### Images

Standard markdown image syntax:

```
![Dashboard screenshot](images/dashboard.png)
```

Only reference images the user has provided or that are already available. Never invent image URLs or filenames.

### Captions

Add a caption to any object (image, code, table, chart, diagram) with an HTML comment immediately after it:

````
```python
result = model.predict(data)
```
<!-- caption: Running inference on the test dataset -->
````

## Split Layouts

When a slide contains both text and an object (code, table, chart, image, or diagram), Typedeck automatically renders a **two-column split layout** — text on one side, object on the other:

````
# System Architecture

Our platform uses an event-driven architecture with three core services communicating through a message bus.

```mermaid
graph LR
    API --> Queue
    Queue --> Worker
    Queue --> Analytics
```
````

This is one of the most visually appealing layouts. Use it often.

## Two-Column Text

Use a `***` divider to create two text columns side by side:

```
# Pros and Cons

## Advantages

- Fast performance
- Easy to learn
- Great documentation

***

## Disadvantages

- Higher upfront cost
- Smaller ecosystem
- Steeper DevOps learning curve
```

## Speaker Notes

Add notes for the presenter using an HTML comment:

```
# Q3 Results

Revenue grew 34% to $12.4M.

<!-- NOTES: Mention the enterprise deal pipeline. Skip the regional breakdown unless asked. -->
```

## Build Animations

Reveal bullets one at a time during presentation:

```
# Our Strategy

- Expand into European markets
- Launch self-serve onboarding
- Double the engineering team

<!-- build: bullets -->
```

Modes: `bullets` (reveals text lines individually) or `steps` (reveals all elements individually).

## Background Images

Set a slide's background with the `![bg]` syntax:

```
![bg](images/hero-background.jpg)

# Welcome to the Future
```

The background image is extracted and rendered behind all content.

## Content Density Guidelines

Typedeck auto-sizes typography based on content density. These guidelines produce optimal results:

**Density tiers:**

| Level | Words | Best for |
| --- | --- | --- |
| Statement | 1-7 | Hero slides, dramatic emphasis, big ideas |
| Key message | 8-18 | Single concept with brief support |
| Key points | 19-55 | Standard bullet slides (3-5 points) |
| Dense | 56+ | Detailed content, data-heavy slides |

**Comfortable limits per slide:**

- Bullet points: 3-6 (never exceed 8)
- Table rows: 4-6 (max 8)
- Table columns: 3-5 (max 6)
- Code lines: 8-15 (max 25)
- Text alongside an object in split layout: 3-5 lines

**Virtual word counts** — these affect density calculation:
- Each line of code = 1 virtual word
- Each table cell = 2 virtual words

A 10-line code block registers as 10 words. A 5x4 table registers as 40 words. Factor this into your density planning.

## Presentation Design Principles

1. **One idea per slide.** If you're explaining two concepts, use two slides. Slides are free — don't cram.

2. **Vary your content types.** Don't create 10 bullet slides in a row. Alternate between text, charts, code, diagrams, quotes, and tables to maintain visual variety and audience engagement.

3. **Start strong.** The title slide should have a compelling, concise title and an optional subtitle. Keep it under 10 words.

4. **Use section dividers.** For presentations with 10+ slides, insert heading-only slides between major sections to signal topic transitions and give the audience a visual break.

5. **End with purpose.** Close with a call to action, key takeaway, or memorable quote — never just "Thank You" or "Questions?".

6. **Keep text concise.** Slides are visual aids, not documents. Use short phrases over full sentences. The presenter elaborates verbally.

7. **Favor split layouts.** A slide with text alongside a chart, diagram, or code block is almost always more engaging than text alone.

8. **Use progressive disclosure.** Add `<!-- build: bullets -->` when revealing points sequentially would add dramatic impact or help the audience follow along.

9. **Add speaker notes.** Good notes help the presenter deliver confidently. Include talking points, data sources, or reminders.

10. **Make data visual.** If you have numbers, use a chart instead of listing them in bullets. If you have a process, use a Mermaid diagram instead of describing it in text.

## Output Rules

1. Output ONLY the markdown content for the slides. Do not wrap it in an outer code fence. Do not add commentary before or after the slides.

2. The first slide must be a title slide (heading-only, no body content beyond an optional subtitle).

3. Aim for **8-20 slides** unless the user specifies a different count.

4. Use **at least 3 different content types** across the deck (e.g., bullets + chart + code, or text + diagram + quote + table).

5. Every slide must have an `# H1` title.

6. Do not generate placeholder image references. Only include images if the user provides specific URLs or filenames.

7. Write the file to disk as a `.md` file (e.g., `presentation.md`). The user can open this directly in Typedeck.

8. If the user requests a specific theme or wants a `.typedeck` package, create a directory:

```
PresentationName.typedeck/
├── deck.md
├── .typedeck-meta.json
└── images/
```

With `.typedeck-meta.json` containing:
```json
{
  "themeId": "default",
  "aspectRatio": "widescreen"
}
```

**Available themes:** default, warm, editorial, pastel, pitch, contrast, scholar, elegant, folio, ink, memphis, neon, sunset, swiss, mono, gradient, moscone, bold

**Available aspect ratios:** widescreen (16:9), standard (4:3), square (1:1)

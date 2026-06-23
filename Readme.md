# Static Layout Page — CSS Demo

A multi-section static portfolio page built with **HTML & CSS only**.  
Demonstrates core CSS layout concepts required for the task.

## What's Demonstrated

| Concept | Where in Code |
|---|---|
| **Box Model** (margin, padding, border) | `.navbar`, `.skill-card`, `.btn-primary`, every section's `padding` |
| **Flexbox** | Navbar, hero actions, project cards, footer |
| **CSS Grid** | Skills grid (3-col), Projects grid (asymmetric 1.5fr + 1fr + 1fr) |
| **Relative Positioning** | `.skill-card:hover` nudge via `transform`, `.hero` as positioning context |
| **Absolute Positioning** | `.hero-tag` pinned to bottom-right of hero section |
| **Responsive Design** | Media queries at 900px and 580px collapse grids |

## Structure

```
layout-project/
├── index.html   ← All sections: Navbar, Hero, Skills, Projects, Contact, Footer
└── style.css    ← All styling, annotated with comments explaining each concept
```

## How to Run

Just open `index.html` in any browser. No build step needed.

## Sections

- **Navbar** — sticky, flexbox, logo + links + CTA
- **Hero** — flexbox column, absolute-positioned availability tag
- **Skills** — CSS Grid (3 columns → 2 → 1 responsive)
- **Projects** — asymmetric CSS Grid (featured wide card + two equal)
- **Contact** — centered flexbox column
- **Footer** — flexbox space-between
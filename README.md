# Santa Teresa — Interactive Story Game

An interactive, text-based adventure game built with HTML and CSS only. 

## About

Santa Teresa is a Choose Your Own Adventure story that happens in a small fictional town in Latin America. In the story, you are the trusted advisor of Doménica Montero, and you help her make important decisions that can change her farm and also the community around her.

The story changes depending on the choices you make, and because of that, there are three possible endings: a good ending, a bad ending, or a neutral ending.

## Technologies

- HTML5
- CSS3 — custom properties, Flexbox, CSS Grid, keyframe animations, media queries

## File Structure

```
.
├── pages/
│   ├── inicio/       ← Starting page of the story
│   ├── decisiones/   ← Decision pages (story branches)
│   └── finales/      ← Ending pages (good, bad, neutral)
├── css/
│   ├── story-theme.css  ← CSS variables and design tokens
│   ├── base.css         ← Global reset and base styles
│   ├── layouts.css      ← Flexbox and CSS Grid layouts
│   ├── components.css   ← Buttons, cards, typography
│   └── animations.css   ← Keyframe animations and transitions
└── assets/
    └── images/          ← Story images
```

## How to Run

### Local (quick test)

1. Download or clone the project files.

2. Open the project folder on your computer.

3. Open `pages/inicio/index.html` in your browser.

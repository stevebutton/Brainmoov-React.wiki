# Section Reference

All valid section IDs for use in URL parameters and postMessage navigation.

---

## Audience Sections

| ID | Title | Description |
|---|---|---|
| `children` | Programme Enfants & Nourrissons | Children and infant programme |
| `adults` | Programme Adultes & Sportifs | Adults and sports programme |
| `seniors` | Programme Seniors | Seniors programme |

## General Sections

| ID | Title | Description |
|---|---|---|
| `intro` | Intro / Home | Opening screen with audience selector |
| `who-detail` | Who We Treat | Overview of all patient audiences |
| `what-detail` | What We Treat | Conditions and treatment categories |
| `process-detail` | Our Treatment Process | Step-by-step treatment methodology |

## About Sections

| ID | Title |
|---|---|
| `about` | About BrainMoove |
| `about-philosophy` | Our Philosophy |
| `about-objectives` | Our Objectives |
| `about-team` | Our Team |
| `about-infrastructure` | Our Infrastructure |
| `about-history` | Our History |

---

## Usage Examples

Deep-link embed (Framer embed URL):
```
https://brainmoov-react.netlify.app/?section=process-detail
```

postMessage from Framer:
```js
iframe.contentWindow.postMessage({ type: 'brainmoove:navigate', section: 'about-team' }, '*')
```

Unknown or missing section IDs fall back to `intro`.

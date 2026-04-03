# BrainMoove React – Documentation

This wiki documents the **BrainMoove React prototype** and its integration with the **Framer marketing site**. The two applications run independently and communicate via a defined protocol described here.

---

## Pages

| Page | Description |
|---|---|
| [Framer Integration](Framer-Integration) | Embedding, deep-linking, and the postMessage protocol |
| [Section Reference](Section-Reference) | All valid section IDs and their descriptions |
| [Development Workflow](Development-Workflow) | Local dev, deploying, and the asset manager |
| [Architecture Overview](Architecture-Overview) | Tech stack, file structure, and key design decisions |

---

## Quick Reference

**Embed URL**
```
https://brainmoov-react.netlify.app/
```

**Deep-link to a section**
```
https://brainmoov-react.netlify.app/?section=children
```

**Framer → React (postMessage)**
```js
iframe.contentWindow.postMessage({ type: 'brainmoove:navigate', section: 'children' }, '*')
```

**React → Framer (listen in Framer for)**
```js
{ type: 'brainmoove:sectionChange', section: 'children' }
```

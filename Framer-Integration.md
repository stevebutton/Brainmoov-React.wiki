# Framer Integration

The React app is embedded in the Framer site as an iframe. The two applications communicate in both directions using the browser `postMessage` API and URL parameters.

---

## Embedding the React App in Framer

Use Framer's **Embed** component pointed at the Netlify URL. Set the frame to **1280 × 720px** — the React app renders at exactly this size with no chrome (no border-radius, no shadow, transparent background).

```
https://brainmoov-react.netlify.app/
```

To load a specific section directly (skip the intro):
```
https://brainmoov-react.netlify.app/?section=children
```

See [Section Reference](Section-Reference) for all valid section IDs.

---

## Framer → React: Navigating the Embed

### Option 1 — URL Parameter (on load)

Pass `?section=<id>` in the embed URL. The React app reads this on mount and starts at that section. Best for embedding a specific section on a dedicated Framer page.

```
https://brainmoov-react.netlify.app/?section=adults
```

### Option 2 — postMessage (dynamic, after load)

Send a message from a Framer code component to navigate the React app while it's running.

```js
// In a Framer code component:
const iframe = document.querySelector('iframe') // or use a ref
iframe.contentWindow.postMessage(
  { type: 'brainmoove:navigate', section: 'seniors' },
  '*'
)
```

The React app validates the section ID and ignores unknown values.

---

## React → Framer: Listening for Section Changes

Every time the user navigates inside the React app, it broadcasts a message to the parent window. Use this in Framer to sync state, update a progress indicator, or trigger animations.

```js
// In a Framer code component:
useEffect(() => {
  const handler = (event) => {
    if (event.data?.type === 'brainmoove:sectionChange') {
      console.log('React app navigated to:', event.data.section)
      // e.g. update Framer state, scroll to a section, etc.
    }
  }
  window.addEventListener('message', handler)
  return () => window.removeEventListener('message', handler)
}, [])
```

---

## Message Protocol Reference

| Direction | `type` | Payload | Description |
|---|---|---|---|
| Framer → React | `brainmoove:navigate` | `{ section: string }` | Navigate React app to a section |
| React → Framer | `brainmoove:sectionChange` | `{ section: string }` | React app notifies Framer of navigation |

All messages use `'*'` as the target origin. Tighten this to the specific Framer domain in production if needed.

---

## Routes

| URL | Renders |
|---|---|
| `/` | Full React app (starts at intro) |
| `/?section=<id>` | Full React app (starts at specified section) |
| `/treatment-finder` | Treatment Finder standalone (in development) |
| `/assets` | Asset Manager (local dev only) |

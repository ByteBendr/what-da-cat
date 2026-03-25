
# WhatDaCat 🐾

## Overview
**WhatDaCat** is a fully client-side web application that allows users to:
- Fetch random cat images from an external API
- Generate personalized “kitty cards” using HTML5 Canvas
- Download generated images
- Persist favorite cards locally using `localStorage`

The app is designed with a playful UI/UX, soft pastel aesthetics, and zero backend dependencies.

---

## Architecture

### Frontend Stack
- **HTML5** (single-page structure)
- **CSS3** (custom properties, animations, responsive layout)
- **Vanilla JavaScript (ES6+)**
- **Canvas API** for image composition

### External Dependencies
- Google Fonts (`Baloo 2`, `Nunito`)
- Font Awesome (icons)
- Cat API: https://api.thecatapi.com

---

## Core Features

### 1. Random Cat Fetching
- Uses `fetch()` to call:
  ```
  https://api.thecatapi.com/v1/images/search?size=full
  ```
- Handles async loading with visual spinner
- Implements graceful error handling

### 2. CORS-Safe Image Handling
Images are converted into Blob URLs to avoid canvas tainting:

```js
const blob = await res.blob();
const blobUrl = URL.createObjectURL(blob);
```

Fallback proxy chain:
- allorigins
- cors.eu.org
- thingproxy

---

### 3. Canvas Card Generation
The app dynamically generates a stylized card using:
- Background palette system
- Image scaling (cover fit)
- Caption rendering (username + cat name)

Rendering pipeline:
1. Draw background
2. Draw borders
3. Clip image region
4. Scale and draw image
5. Render typography + decorations

---

### 4. Local Storage Persistence (CatBox)

Stored structure:
```json
{
  "id": number,
  "catUrl": string,
  "dataUrl": string,
  "username": string,
  "catname": string,
  "palette": object,
  "saved": string
}
```

- Max capacity: 30 items
- Stored under key: `whatdacat_box`

---

### 5. Download System
- Uses `canvas.toDataURL("image/png")`
- Creates temporary `<a>` element for download trigger

---

## UI Components

### Main Components
- Cat Display Frame
- Action Buttons (Fetch / Keep)
- Naming Form
- Preview Modal
- CatBox Grid

### UX Enhancements
- Toast notifications
- Hover animations
- Loading overlays
- Responsive grid layout

---

## State Management

Global variables:
```js
let currentCatUrl;
let currentCatBlobUrl;
let currentUsername;
let currentCatname;
let currentPalette;
```

No framework is used — state is handled manually.

---

## Performance Considerations

- Lazy loading for CatBox images
- Blob URL reuse and cleanup (`URL.revokeObjectURL`)
- Minimal DOM reflows
- No external state libraries

---

## Security Considerations

- No backend = minimal attack surface
- CORS handled via proxy fallback
- No user authentication or sensitive data storage

---

## Limitations

- Depends on third-party API availability
- Proxy fallback may fail in some environments
- LocalStorage limit (~5MB)
- No cloud sync

---

## Possible Improvements

- Add backend for user accounts
- Cloud sync for CatBox
- Drag & drop export
- Social sharing
- PWA support
- Dark mode

---

## How to Run

1. Download the project
2. Open `index.html` in any modern browser

OR serve locally:

```bash
python -m http.server
```

---

## License

MIT License

---

## Author Notes
This project is a great example of:
- Pure frontend architecture
- Canvas image manipulation
- Local persistence without backend
- Clean UI design with CSS variables

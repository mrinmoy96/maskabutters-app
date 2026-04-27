# 🥜 Reviews Section — Component Docs

A fully interactive, themeable **customer reviews carousel** built with React. Includes a live review submission modal with form validation and a success screen.

---

## 📁 Files

| File | Purpose |
|------|---------|
| `ReviewsSection.jsx` | Main reviews section with carousel, score panel, and style switcher |
| `WriteReviewModal.jsx` | Modal form for submitting a new review |

---

## 🚀 Quick Start

```jsx
import ReviewsSection from './ReviewsSection'

function App() {
  return <ReviewsSection />
}
```

> `WriteReviewModal` is used **internally** by `ReviewsSection` — you don't need to import it separately.

---

## 📦 ReviewsSection.jsx

The main section component. Renders everything — score panel, style switcher, sliding carousel, and the "Write a Review" trigger.

### Features

- **5 visual themes** — switch card styles on the fly
- **Sliding carousel** — smooth `translateX` animation with auto-play every 4 seconds
- **10 reviews** — circular infinite loop with dot indicators + arrow navigation
- **Live review injection** — newly submitted reviews appear instantly at position 0
- **Score panel** — overall rating, star distribution bars, and highlight stats
- **No external dependencies** — pure React + inline styles, no CSS modules needed

### Themes

| Name | Look & Feel |
|------|------------|
| `Simple` | Dark background, gold stars, minimal serif — inspired by dark UI cards |
| `Classic` | Clean white cards with action buttons — dashboard/admin style |
| `Joyful` | Pastel backgrounds, quote marks, colored accent badges |
| `Vibrant` | Bold full-bleed gradients, white text, glowing shadows |
| `Premium` | Teal top-banner card, elegant serif font, green accents |

### Props

This component takes **no props** — all data is self-contained. To connect to a real API, replace `initialReviews` with a `fetch` call inside a `useEffect`.

### Adding Your Own Reviews

Edit the `initialReviews` array at the top of the file. Each review object takes:

```js
{
  name: 'Rahul G.',       // Reviewer name
  loc: 'Delhi',           // City
  avatar: 'RG',           // 2-letter initials
  color: '#7e22ce',       // Avatar text + accent color
  bg: '#fdf4ff',          // Avatar background color
  rating: 5,              // 1–5
  title: 'Great product!',
  text: 'Full review text...',
  date: 'March 2025',
  helpful: 42,            // Initial helpful count
  size: '500g',           // '300g' | '500g' | '1 Kg'
  role: 'Nutritionist',   // Reviewer role/title
}
```

---

## 📦 WriteReviewModal.jsx

A two-step modal triggered by the **"Write a Review"** button.

### Features

- **Step 1 — Form**
  - Name + City (2-column grid)
  - Size selector toggle (300g / 500g / 1 Kg)
  - Animated star picker with hover labels (Poor → Excellent)
  - Sub-ratings for Taste, Texture, Value for Money
  - Review title input
  - Review textarea with live character counter (30 min / 500 max)
  - Inline validation — highlights errors on submit
  - Verified purchase checkbox

- **Step 2 — Success screen**
  - Animated 🎉 pop-in icon
  - Personalized thank-you with reviewer's first name
  - Live preview card showing how the review will appear

- **Overlay behavior** — click outside the modal to close; body scroll is locked while open

### Props

| Prop | Type | Description |
|------|------|-------------|
| `isOpen` | `boolean` | Controls modal visibility |
| `onClose` | `function` | Called when modal is dismissed |
| `onSubmit` | `function(review)` | Called with the review object on submission |
| `theme` | `object` | `{ accent, bg, text, sub }` — inherits active theme colors |

### onSubmit Payload

```js
{
  name: 'Sneha M.',
  loc: 'Pune',
  size: '300g',
  rating: 4,
  title: 'Kids approved!',
  text: 'My 8-year-old thinks it tastes like Nutella...',
  date: 'Just now',
  helpful: 0,
  avatar: 'SM',         // auto-generated from name initials
}
```

---

## 🔗 How They Work Together

```
ReviewsSection
│
├── renders score panel, style switcher, carousel
│
├── "Write a Review" button → setModalOpen(true)
│
└── WriteReviewModal
    ├── user fills form → onSubmit(review)
    ├── ReviewsSection prepends review to reviewList
    ├── carousel resets to index 0 (shows new review first)
    └── modal shows success screen → user clicks Done → modal closes
```

---

## 🎨 Theme Customization

Each theme controls the entire section's color system via the `THEME` object in `ReviewsSection.jsx`:

```js
const THEME = {
  Simple: {
    bg: '#0d0d0d',        // section background
    text: '#fff',         // headings
    sub: '#888',          // subtext / labels
    accent: '#f4c430',    // stars, buttons, highlights
    pill: '#1e1e1e',      // inactive filter button bg
    pillText: '#ccc',     // inactive filter button text
  },
  // ...other themes
}
```

To add a new theme, add an entry to `THEME` and push its name into the `STYLES` array.

---

## 🛠 Dependencies

- React `^18`
- No third-party UI libraries
- No CSS modules — all styles are inline

---

## 📌 Notes

- The carousel renders **4 cards at a time** (prev + current + next + next+1) to keep the outgoing card visible during the slide animation.
- Auto-play resets to a fresh 4-second interval whenever the user manually navigates.
- Newly submitted reviews are assigned a **random color/bg pair** from a preset palette so they visually match the existing card styles.

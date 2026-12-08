# Local Game Shop Website (Showcase)

A responsive storefront-style website I built for a local trading card and tabletop game shop. This repository is a **showcase only**: it contains screenshots and selected code excerpts, not the full project. All names, contact details, and content shown are placeholders.

Built by myself with AI-assisted development, 2026.

## Tech Stack

- **Next.js** (App Router) with **React** and **TypeScript**
- **Tailwind CSS** (v4) with a centralized theme
- Designed for deployment on a managed hosting platform

## Screenshots

### Home Page (Desktop)
![Home Page (Desktop)](screenshots/home_page_desktop.png)

### Home Page (Mobile)
![Home Page (Mobile)](screenshots/home_page_mobile.png)

### Mobile Hamburger Menu
![Mobile Hamburger Menu](screenshots/mobile_hamburger_menu.png)

### Inventory and Events Preview
![Inventory and Events Preview](screenshots/inventory_events_home_previews.png)

### Events Page (Calendar View)
![Events Page (Calendar View)](screenshots/calendar_view_events.png)

### Events Page (List View)
![Events Page (List View)](screenshots/events_page_list_view.png)

## Features

- Responsive layout with a mobile hamburger menu, built with keyboard navigation and ARIA labeling
- Events page with type filters and a month calendar view
- Shared layout, header, and footer; reusable `Button`, `Container`, and card components
- Site content and navigation driven from a single config file, so pages are easy to add or remove
- Design tokens (colors, fonts) defined in one place for easy rebranding
- Placeholder inventory UI, structured so a commerce platform can be connected later

## Code Highlights

### Calendar View Algorithm

```tsx
// Build a month grid: leading blanks, then days 1..N.
// A 7-column CSS grid wraps the flat array into weeks automatically.
const firstWeekday = new Date(year, month, 1).getDay();
const daysInMonth = new Date(year, month + 1, 0).getDate();

const cells: (number | null)[] = [
  ...Array(firstWeekday).fill(null),
  ...Array.from({ length: daysInMonth }, (_, i) => i + 1),
];

// Group events by date in a single pass.
const byDate: Record<string, ShopEvent[]> = {};
for (const event of events) {
  (byDate[event.date] ??= []).push(event);
}
```

### Variant-driven `Button` component

```tsx
const variants = {
  primary: "bg-brand-strong text-brand-contrast hover:opacity-90",
  secondary: "bg-secondary text-secondary-contrast hover:opacity-90",
};

type ButtonProps = {
  children: ReactNode;
  href?: string;
  variant?: keyof typeof variants;
};

export default function Button({ children, href, variant = "primary" }: ButtonProps) {
  const classes = `inline-block rounded px-5 py-2 font-semibold transition ${variants[variant]}`;
  return href ? (
    <Link href={href} className={classes}>{children}</Link>
  ) : (
    <button className={classes}>{children}</button>
  );
}
```

### Centralized theme (Tailwind v4)

```css
@theme {
  --color-brand: #c8501f;
  --color-secondary: #1e2a38;
  --color-surface: #f3e9d2;
  --color-ink: #1e2a38;
}
```

### Close a dropdown on outside click or Escape

```tsx
useEffect(() => {
  if (!open) return;

  function onPointerDown(e: PointerEvent) {
    if (!wrapperRef.current?.contains(e.target as Node)) setOpen(false);
  }
  function onKeyDown(e: KeyboardEvent) {
    if (e.key === "Escape") setOpen(false);
  }

  document.addEventListener("pointerdown", onPointerDown);
  document.addEventListener("keydown", onKeyDown);
  return () => {
    document.removeEventListener("pointerdown", onPointerDown);
    document.removeEventListener("keydown", onKeyDown);
  };
}, [open]);
```

### Typed, config-driven navigation

```ts
export const navLinks = [
  { label: "Home", href: "/" },
  { label: "Inventory", href: "/inventory" },
  { label: "Events", href: "/events" },
];
```

## What I Practiced

Component composition, client vs. server components, state and effects, accessibility (ARIA, focus handling), responsive design, and structuring data so the UI stays independent of its data source.

---

*Source code for the full project is private.*

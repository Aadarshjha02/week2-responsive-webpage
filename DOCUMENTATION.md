---
title: "Week 2: Responsive Web Design"
author: "Aadarsh Rajesh Jha"
---

# Objective
Build a webpage that adapts to phones, tablets and desktops.

# Planning
The page is a sample trekking website with a header, hero image, trip cards, about section and footer. The design is mobile first: base styles suit phones, and media queries add layout for wider screens.

# Methods used
- Viewport meta tag so phones use their real width.
- CSS Grid for trip cards and Flexbox for the header.
- Fluid image with `max-width`, `width` and `object-fit: cover`.
- `clamp()` for heading size and spacing.
- CSS variables for colours and gaps.

# Layout adjustments

| Item | Phone (below 600px) | Tablet (600 to 999px) | Desktop (1000px and up) |
|---|---|---|---|
| Header | Stacked, centred | One row | One row |
| Trip cards | 1 column | 2 columns | 4 columns |
| Image height | 220px | 300px | 420px |
| Hero text | Centred | Centred | Left aligned |

# Challenges and strategies
- **Image distortion:** changing width and height can stretch an image. `object-fit: cover` crops it instead.
- **Crowded cards:** four cards do not fit a phone, so the number of columns grows with screen width.
- **Heading size:** `clamp()` sets a minimum and maximum size.
- **Navigation space:** links are allowed to wrap and have extra padding for touch.

# Testing method
In Chrome, press F12, then Ctrl+Shift+M, and set widths of 375px, 768px and 1366px.

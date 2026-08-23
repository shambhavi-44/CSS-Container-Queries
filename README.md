# CSS Container Queries - Responsive Product Card

A practical demonstration of CSS Container Queries using a reusable product card component.

The project shows how components can respond to the size of their own parent container instead of relying only on the browser viewport.

---

## 📌 Project Objective

The goal is to understand and practice:

- CSS Container Queries
- `container-type`
- `container-name`
- `@container`
- Inline-size queries
- Container-based breakpoints
- Reusable responsive components
- Nested/container-based layouts
- CSS Grid
- Flexbox
- Media Queries

---

## 🧩 What Are Container Queries?

A Media Query responds to the size of the browser viewport.

Example:

```css
@media (max-width: 700px) {
    .product-card {
        /* Changes based on browser width */
    }
}
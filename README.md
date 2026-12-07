# taks-stylelint-order

Comprehensive CSS properties ordering configuration for stylelint-order.

## Installation

```bash
npm install --save-dev taks-stylelint-order stylelint stylelint-order
```

## Usage

Add this config to your stylelint configuration:

```js
{
  "plugins": ["stylelint-order"],
  "extends": ["taks-stylelint-order"]
}
```

## Properties Order

The properties are ordered in the following categories:

1. Cascading and Inheritance
2. Generated Content
3. Positioned Layout
4. Anchor Positioning
5. Containment Module
6. Display
7. Grid Layout
8. Flexible Box
9. Box Alignment Module
10. Gap Decorations
11. Float
12. Multi-column Layout
13. Overflow
14. Overscroll Behavior
15. Masking
16. Box Sizing
17. Box Model
18. Borders
19. Shapes
20. Images
21. Lists and Counters
22. Tables
23. Color Adjustment
24. Backgrounds
25. Color
26. Compositing and Blending
27. Fragmentation
28. Writing Modes
29. Fonts
30. Inline Layouts
31. Text Module
32. Text Decoration
33. Ruby Annotation Layout
34. MathML
35. Filter Effects
36. SVG
37. Scroll Snap
38. Scrollbars Styling
39. Basic User Interface
40. Motion Path
41. Viewport Positioning
42. Transforms
43. Interpolate Size
44. Will Change
45. Transitions
46. Animations
47. Scroll-driven Animations
48. Animation Triggers
49. View Transitions Module

Within each category:

- Shorthands come before their longhands, and longhands follow the order the specification gives for the shorthand.
- Physical properties come before logical ones.
- At-rule descriptors (`@property`, `@font-face`, `@counter-style`, `@page`, `@view-transition`, etc.) sit in the related category.
- Properties that only work with a vendor prefix are listed without the prefix (e.g. `text-stroke`, `line-clamp`). stylelint-order sorts the prefixed form at that position.

For the complete order, please check the [index.js](./index.js) file.

## Requirements

- Node.js 14+
- stylelint 14+
- stylelint-order 6+

## License

MIT © TAK

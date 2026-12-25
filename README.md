# Design foundations

A small, open starting point for designers building accessible, consistent interfaces. These values are examples to adapt, not a finished component library.

## Get started

Create variables in your design tool using the names and values below. Apply semantic colors to a simple screen and use the spacing scale for layout. Test with real content, keyboard navigation, zoom and contrast tools before shipping.

## Color

| Role | Value | Example use |
| --- | --- | --- |
| surface/default | #FFFFFF | Page background |
| text/default | #111827 | Body text on the default surface |
| text/muted | #6B7280 | Secondary text on the default surface |
| action/primary | #1D4ED8 | Primary action background |
| text/on-primary | #FFFFFF | Label on the primary action |

Check every foreground/background pairing in context. Aim for at least 4.5:1 for normal text, 3:1 for large text and meaningful UI boundaries; do not rely on color alone to convey state.

## Type and spacing

Start with 16 px body text at 1.5 line height. Use a clear hierarchy and allow text to resize without clipping. For spacing, start with a 4 px base: 4, 8, 12, 16, 24, 32 and 48 px. Choose values by relationship, not decoration.

## Interaction checklist

Give controls clear labels and visible focus. Make all actions keyboard accessible, keep focus order logical, and provide text for errors and status. Check touch target size and test at 200% zoom with content reflow.

## Next steps

This is an early draft. Add documented button and form patterns, examples for light and dark themes, and tested design files as the project grows. Open an issue to suggest an improvement or submit a pull request with the problem, proposed change, and how it was tested.

## License

MIT. See [LICENSE](LICENSE).

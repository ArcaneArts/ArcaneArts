---
name: ux
description: Fill gaps in UI and UX design when the request and project leave choices open. Use when designing, building, or refining interfaces, navigation, forms, themes, motion, or UI copy. Follow explicit requirements and existing project rules first.
---

# UX defaults

Apply these defaults only where no requirement or project convention already answers the question. Keep the existing design system and tech stack. Don't restyle unrelated screens or migrate an app to apply this skill. Choose breakpoints, colors, and timings that fit the work instead of asking the user to pick values.

## Stack and visual style

- When the stack is open, use React and shadcn. Use `$reactbits` for React Bits integration and as the reference for cards and motion. Adapt components to the app instead of copying demo styling wholesale. Assume `$reactbits` and `$unslop` are available.
- Support Light, Dark, and System. Default to System and follow live system theme changes while it is selected.
- Keep the overall UI mostly monochrome. Any accent hue is fine, including in dark mode, but use it sparingly. Use deep charcoal, restrained shading, and readable text in dark mode.
- Use whitespace and alignment before dividers. Keep cards light: blur what's behind a card when there's imagery or content to show through. Otherwise, use a subtly shaded fill and a thin outline. Skip heavy shadows and nested cards.
- Set corner rounding through a shared default with small local adjustments. Leave room around important information. Prefer a chart or other visual when it makes a pattern or comparison easier to see.

## Navigation and forms

Choose the layout that fits the available width, including narrow windows and split view.

| Layout | Primary navigation | Modal presentation |
| --- | --- | --- |
| Phone | Bottom app bar with tabs | Bottom flyout with iOS-style behavior, never a centered dialog |
| Tablet | Master-detail sidebar beside the selected content | Animated shadcn dialog, never a phone flyout |
| Wide web or desktop | Sidebar tabs | Animated shadcn dialog, never a phone flyout |

Start from what the person came to do. A notes list is for finding and opening notes. Put a `+` in the top right of its header to open Create Note. Don't put a permanent creation form in a card. Likewise, open Change Password from the relevant account setting instead of laying out the form on the settings screen.

Implement the dialog and flyout as the same interaction with the same fields, actions, and dismissal policy. Change the presentation, not the flow. Use the existing dialog component on non-React stacks. Borrow the flyout behavior from iOS without copying its native controls.

- Fit a short desktop or tablet dialog to its contents near the center. Even a full-screen dialog leaves a padded backdrop around it.
- On phones, fit the flyout to its contents. A short form, such as a rename field with a checkbox, sits just above the on-screen keyboard. If content doesn't fit, grow to the available height and scroll the content. An explicitly full-screen flyout reaches the top without an extra gap.
- Allow a single-input form to close via `X`, backdrop tap or click, or swipe-down on a phone, even when the flyout is full-screen. Discard unsaved edits without an extra prompt.
- Make multi-input forms close only through an explicit action. Use `X` to cancel. Don't dismiss through backdrop taps or clicks, or a swipe.
- In a swipe-dismissible flyout, a downward drag first scrolls the content back to the top. Only once the content reaches the top should the flyout start following the drag.

## Motion and feedback

- Fade or fade-up UI entrances. Use about 250 ms or 400 ms as starting points and choose what feels right. Use exponential ease-out for transitions across the app and respect reduced-motion preferences.
- Give mobile tab switches, navigation, and actions like Confirm, OK, Send, and Done a subtle iOS-style haptic tick. Use a distinct confirmation haptic for successful completion. If haptics aren't available, skip them without adding a substitute effect.
- Make toasts, notifications, and other nonblocking alerts float and blur what's underneath. Fade and slide them in and out. Stack concurrent notices and let people dismiss each one. Use the dialog or flyout for a blocking alert.

## Copy

Use `$unslop` for UI copy. Keep words that tell someone what to do, what happened, or what will change. Cut subtext that repeats the title or describes the obvious. `Rename note` doesn't need `Enter a new name for your note` beneath it.

---
name: ux
description: Use for any task that designs, builds, or changes a UI, including prototypes and small UI edits. Apply early to fill gaps in layout, navigation, styling, motion, forms, and interactions. Follow explicit requirements and existing project rules first.
---

# $ux

Consult this skill before choosing UI components or layouts, even for a quick prototype or when the stack is already specified. Apply these defaults only where no requirement or project convention answers the question. Stock component styling doesn't fill those gaps by itself. Keep the existing design system and tech stack. Don't restyle unrelated screens or migrate an app to apply this skill. Choose breakpoints, colors, and timings that fit the work instead of asking the user to pick values.

## Start with the user's task

- Ask what someone came to this screen to see or do. Give that task most of the space. Open a short secondary workflow from an action where it makes sense instead of leaving its form on the page in a card. Keep a form inline or on its own screen when completing it is the main task.
- Use the header to identify the current view or object and put key actions within reach. If the object's title is editable, use the editable title as the heading instead of stacking an extra toolbar for secondary metadata above it. Keep the layout aligned with the content. Don't add a row just to fill it.
- Put useful but lower-priority metadata in a footer or another quiet spot. Before adding copy, a badge, or a status dot, ask what it changes about the user's understanding or next action. Cut repeated headings, obvious instructions, and always-on labels for implementation details. Keep practical consequences, such as work that won't survive closing the app, visible where they matter. Use `$unslop` for UI copy.

## Stack and visual style

- When the stack is open, use React and shadcn. Use `$reactbits` for React Bits integration and as the reference for cards and motion. Adapt components to the app instead of copying demo styling wholesale. Assume `$reactbits` and `$unslop` are available.
- Support Light, Dark, and System. Default to System and follow live system theme changes while it is selected.
- Keep the overall UI mostly monochrome. In dark mode, use a neutral near-black or deep charcoal canvas, soft tonal contrast, and readable text. Any accent hue is fine. Save most of it for primary actions and selected states.
- Make the app shell one continuous surface with one background color. Use the same fill across the sidebar, its header and footer, and the main content header, body, and footer. Don't add divider lines, outlines, or a separate panel tint to mark their boundaries. This includes the sidebar-content seam, nav-to-list break, sidebar footer, and lines under headers or above footers. Use whitespace, alignment, and typography to group content. A selected row or button can still have its own fill.
- Give the page generous outer gutters and clear space between the heading and content. Align the title and content to the same edge.
- Reserve cards for content, not for framing parts of the shell. Keep cards light: blur what's behind them when imagery or content shows through. Otherwise use a subtly shaded fill and, if needed, a faint outline. Skip heavy shadows and nested cards.
- Set corner rounding through a shared default with small local adjustments. Leave room around important information. Prefer a chart or other visual when it makes a pattern or comparison easier to see.

## Navigation

Choose the layout by available width, not device type. A desktop window or split view at phone width uses the phone layout, including its flyouts.

| Layout | Primary navigation | Modal presentation |
| --- | --- | --- |
| Phone | Bottom app bar with tabs | Bottom flyout with iOS-style behavior, never a centered dialog |
| Tablet | Master-detail sidebar beside the selected content | Animated shadcn dialog, never a phone flyout |
| Wide web or desktop | Sidebar tabs | Animated shadcn dialog, never a phone flyout |

In the bottom app bar, space tabs evenly and center a consistent icon above each visible label. At rest, leave the tab backgrounds clear, including the selected tab. Accent the selected icon and label and mute inactive tabs while keeping them readable. Show a soft rounded fill on hover and make that fill one step brighter on press. These are interaction states, not a persistent selection pill. Animate the change quickly with no layout shift. Only show hover on hover-capable input, and keep keyboard focus visible and distinct from selection.

## Dialogs and flyouts

Implement the dialog and flyout as the same interaction with the same fields, actions, and dismissal policy. Change the presentation, not the flow. Use the existing dialog component on non-React stacks. Borrow the flyout behavior from iOS without copying its native controls.

- Fit a short desktop or tablet dialog to its contents near the center. Even a full-screen dialog leaves backdrop space around it. On dialogs and flyouts, use the panel fill and backdrop to define the edge. Remove decorative borders, rings, and bright outlines from the panel itself, including stock component styles. Keep visible focus indicators on interactive controls.
- At phone width, bottom-anchor and vertically shrink-wrap short flyouts, including destructive confirmations and single-field forms. They enter from the bottom and sit at the bottom of the visible viewport, allowing for the safe area. When the keyboard opens, move the flyout up to sit just above it. Never center a short flyout or stretch it to full height. If content doesn't fit, grow to the available height and scroll the content. An explicitly full-screen flyout reaches the top without an extra gap.
- If a simple flow can be canceled, treat tapping or clicking the backdrop or swiping down on a phone as Cancel. This includes destructive confirmations: only the explicit confirm action can commit the change. Short, simple single-input forms can also close this way or via `X`, even in a full-screen flyout. Discard unsaved input without an extra prompt.
- Protect complex or multi-input forms from incidental dismissal. Require an explicit Cancel or `X`, even if Cancel is already offered. Don't close them on backdrop taps, clicks, or swipes.
- In a swipe-dismissible flyout, a downward drag first scrolls the content back to the top. Only once the content reaches the top should the flyout start following the drag.

## Motion and feedback

- Fade or fade up on entrance. Start around 250 ms for small pieces and 400 ms for larger ones. Use exponential ease-out for transitions. Honor reduced-motion preferences.
- Give mobile tab switches, navigation, and actions like Confirm, OK, Send, and Done a subtle iOS-style haptic tick. Use a distinct confirmation haptic for successful completion. If haptics aren't available, skip them without adding a substitute effect.
- Make toasts, notifications, and other nonblocking alerts float and blur what's underneath. Fade and slide them in and out. Stack concurrent notices and let people dismiss each one. Use the dialog or flyout for a blocking alert.

### Stagger entrances by default

- When a group enters, fade its sibling blocks upward in reading order, including large tiles and static or noninteractive cards. Treat each card or section as one unit. Don't cascade its labels and icons separately or pile up delays across nested groups. Keep persistent navigation and immediate feedback out of the queue.
- Start the first item immediately and overlap the rest so the group reads as one wave. Start each item slightly below its resting position, about 10–12 px, with optional subtle scale from about 98%. A step of about 35 ms is a starting point, not a fixed rule. Cap the delay around 400 ms and start the remaining items together at the cap so even a long grid settles in under a second.
- For a simple cascade, prefer a shared opt-in CSS pattern over per-item timers or a new motion dependency. Animate opacity and transform without shifting layout. Apply the starting pose during the delay so items don't flash first. Put entrance motion on an outer wrapper if hover or press transforms run inside it.
- Play the wave when a group first appears or a view is genuinely re-entered. Keep item identities stable so refetches and ordinary re-renders don't replay the wave; newly inserted items can enter on their own. Don't delay access to controls. Show a focused item immediately, and skip both the motion and delays when reduced motion is on.

## Check the result

For the UI you're changing, inspect the relevant widths and interaction states:

- Look for stock divider lines or dialog outlines, forms that compete with the page's main task, metadata crowding out the heading, and status text that doesn't say anything useful.
- Check the bottom bar at rest, on hover, while pressed, and with keyboard focus. Selection should stay clear without a filled pill or a shift in size or position.
- Open a short flyout at phone width and check it with the keyboard open when applicable. Exercise outside dismiss and swipe on a simple flow; verify they cancel without committing. Check that the same gestures leave complex forms open.
- Check a short and a long group reveal where applicable. Look for flashes, a drawn-out tail, or hover movement that competes with the entrance. Verify ordinary updates don't replay it and reduced motion reveals everything immediately.

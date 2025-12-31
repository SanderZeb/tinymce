## About the patch

The tree component wasn't following W3C accessibility guidelines for keyboard navigation. Proper navigation couldn't be achieved by users who rely on keyboard-only interaction - arrow keys didn't behave as expected based on standard patterns.

## Arrow key behavior

This is the main change really. How arrow keys work has been reworked depending on what's focused.

When a leaf item is focused, pressing left arrow moves focus up to the parent directory - pretty standard pattern. Right arrow is blocked here since there's nowhere to go.

Directories are handled a bit differently. Right arrow expands it when collapsed, but if already open then focus moves to first child node (that's the W3C way). Left arrow collapses an expanded directory, or if already collapsed it moves focus to parent. Empty directories - right arrow just gets blocked, nothing to expand into.

## Alloy framework update

An `allowHorizontal` option was added to the Flow keying mode. It works basically the same way as the existing `allowVertical` option. This was needed because left/right keys are used for expand/collapse in tree navigation, not for moving between siblings like in a regular flow.

## Styling fixes

Bunch of CSS changes in tree-button.less were done. Hover colors now use proper theme variables (`@hover-background-color`, `@active-text-color`) - before it was using this weird computed `multiply()` thing. Also removed `.tox-trbtn.tox-trbtn-more`, wasn't used anywhere.

Chevron rotates 90deg now when directory is expanded. The `tox-tree--directory--expanded` class gets added to directory element and that triggers it. Animation got better too - replaced the max-height hack with proper height transitions. `Sliding` behavior handles this, uses `tox-tree--directory__children--growing` and `tox-tree--directory__children--shrinking` classes.

There was this bug where hovering menu button inside directory label would mess up background colors. Fixed - resets to default now.

The chevron `fill` rule was moved out of `.tox-chevron svg` selector, so it doesn't override theme colors anymore.

## Other changes

Leaf labels are now rendered as `<div>` instead of `<span>`. Get `tox-trbtn--enabled` class when selected plus `aria-selected` attribute. A unique ID is generated for each tree instance for broadcasting selection state between items. Proper aria-selected support was added for leaf items, and the `aria-expanded` attribute is only applied to directories when they actually have children.

Trees are expected to work a certain way by screen reader users and keyboard-only users. These patterns have been documented by W3C and they're now being followed properly.

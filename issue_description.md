# Tree component keyboard navigation doesn't follow W3C accessibility guidelines

## Problem

The tree component in TinyMCE dialogs isn't properly navigable via keyboard. Arrow key behavior doesn't match standard tree widget patterns, which makes it harder for keyboard and screen reader users to work with. Also, expanded directories aren't getting the `tox-tree--directory--expanded` class applied, so the existing LESS styles for showing expanded state don't work.

## Expected Behavior

Per W3C WAI-ARIA Authoring Practices for tree widgets:

### Right Arrow

- On a closed directory: expand the directory, keep focus on the directory label
- On an open directory: move focus to the first child node
- On a leaf (file) node: do nothing

### Left Arrow

- On a child node inside a directory: move focus to the parent directory's label
- On an expanded directory: collapse it, keep focus on the directory label
- On a collapsed directory at root level: do nothing

### Down Arrow

- Move focus to the next visible/focusable tree node without expanding or collapsing

### Up Arrow

- Move focus to the previous visible/focusable tree node without expanding or collapsing

### Tab / Shift+Tab

- Should navigate between tree items and their menu buttons (if present)

## Environment

- TinyMCE dialogs containing tree component
- Modern browsers

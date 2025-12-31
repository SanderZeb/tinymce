# Test Failure Analysis

## Summary
Only 1 test out of 11 tests failed. The failing test is checking keyboard navigation behavior for tree components according to W3C accessibility guidelines. The root cause is that the AI agent's solution incorrectly adds and retains a `tox-tree--directory__label--active` class on directory labels, which is not present in the gold standard solution.

---

## Failing Test Details

### Test: TINY-9640: Tree is navigable with keyboard according to a11y recommendations from w3c

**Location**: `modules/tinymce/src/themes/silver/test/ts/headless/components/tree/TreeTest_oracle.ts:176`

#### a) Expected Output
The test expects that after pressing the right arrow key twice on an expanded directory (first to expand it, then to move focus to the first child), the subdirectory label element should have focus without the `tox-tree--directory__label--active` class:

```html
<div role="button" tabindex="-1"
     class="tox-tree--directory__label tox-trbtn tox-tree--directory__label--visible"
     data-alloy-tabstop="true"></div>
```

#### b) Actual Output
The subdirectory label has the unexpected `tox-tree--directory__label--active` class:

```html
<div role="button" tabindex="-1"
     data-alloy-tabstop="true"
     class="tox-tree--directory__label tox-trbtn tox-tree--directory__label--visible tox-tree--directory__label--active"></div>
```

The extra class present is: `tox-tree--directory__label--active`

#### c) Analysis of Why the Test Fails

**Root Cause**: The AI agent's solution incorrectly adds a `Toggling` behavior to directory labels that adds/removes the `tox-tree--directory__label--active` class.

**In the Agent's Solution** (`modules/tinymce/src/themes/silver/main/ts/ui/dialog/Tree.ts`, lines 213-219):
```typescript
buttonBehaviours: Behaviour.derive([
  Toggling.config({
    toggleOnExecute: true,
    toggleClass: 'tox-tree--directory__label--active'
  }),
  ...(visible ? [ Tabstopping.config({}) ] : [])
])
```

This configuration causes the directory label button to toggle the `tox-tree--directory__label--active` class whenever it is executed (clicked or activated). The problem is:

1. When a directory is collapsed and the user presses the right arrow key on it, the agent's `handleRightArrow` function (lines 114-122) expands the directory by calling `Toggling.on` on both the directory component AND the label component
2. The label's Toggling behavior adds the `tox-tree--directory__label--active` class
3. This class remains on the label even after focus moves to a child element
4. When the test checks focus on the subdirectory label (which was a child of the expanded directory), it finds this active class still present from when it was programmatically focused/toggled

**In the PR (Gold Standard) Solution**:
The directory label does NOT have a `Toggling.config` at all. Instead, it only has:
- Tabstopping config (if visible)
- AddEventsBehaviour for handling keyboard events directly

The PR solution handles keyboard navigation by:
1. Using custom keyboard event handlers in `AddEventsBehaviour`
2. Toggling only the parent directory component's expanded state (not the label itself)
3. Managing focus movements directly without relying on toggling classes on the label

This means labels never get the `tox-tree--directory__label--active` class, which is what the test expects.

#### d) Comparison with Gold Standard Solution

**Key Differences:**

1. **Directory Label Toggling Behavior**:
   - **Agent**: Adds `Toggling.config` with `toggleClass: 'tox-tree--directory__label--active'` to directory labels
   - **PR**: Does NOT add Toggling behavior to directory labels at all

2. **Keyboard Event Handling**:
   - **Agent**: Uses the tree-level keying configuration (`mode: 'special'`) with handlers like `handleRightArrow` that manually manipulate the DOM and toggle components
   - **PR**: Adds `AddEventsBehaviour` directly to leaf labels and directory labels to handle keyboard events at the component level, with proper event ordering

3. **Focus Management**:
   - **Agent**: Uses direct DOM `.focus()` calls (e.g., `firstChild.dom.focus()`)
   - **PR**: Uses Alloy's `Focusing.focus()` API for proper component-level focus management

4. **Architecture**:
   - **Agent**: Centralized keyboard handling at tree level with helper functions
   - **PR**: Distributed keyboard handling at individual component level (leaf labels and directory labels each handle their own keyboard events)

#### e) How the Test Could Be Fixed

To fix this failing test, the agent's solution needs to be modified to remove the `Toggling` behavior from directory labels:

**Changes needed in `renderDirectoryLabel` function**:

1. Remove the `Toggling.config` from buttonBehaviours:
```typescript
// REMOVE THIS:
Toggling.config({
  toggleOnExecute: true,
  toggleClass: 'tox-tree--directory__label--active'
}),
```

2. Add `AddEventsBehaviour` to handle keyboard events directly on the label (similar to PR solution)

3. Update the `handleRightArrow` and `handleLeftArrow` functions to NOT toggle the label component:
```typescript
// REMOVE lines 119-122 in handleRightArrow:
SelectorFind.descendant<HTMLElement>(directoryEle, '.tox-tree--directory__label').each((labelEle) => {
  treeComp.getSystem().getByDom(labelEle).toOptional().each((labelComp) => Toggling.on(labelComp));
});

// REMOVE lines 70-72 in handleLeftArrow:
SelectorFind.descendant<HTMLElement>(directoryEle, '.tox-tree--directory__label').each((labelEle) => {
  treeComp.getSystem().getByDom(labelEle).toOptional().each((labelComp) => Toggling.off(labelComp));
});
```

#### f) Clarity of Requirements in Issue Description

**Was this requirement clear from the issue?**

Partially clear, but implementation details were not specified.

The issue at `/workdir/issue.txt` clearly specifies:
- The expected keyboard navigation behavior (W3C WAI-ARIA guidelines)
- Right arrow on closed directory should expand it and keep focus
- Right arrow on open directory should move focus to first child
- Left arrow behaviors

**What was NOT clear:**
- How to implement the expanded state visually (which CSS classes to use)
- Whether the directory label itself should have toggling behavior
- The exact class names for different states (the issue mentions `tox-tree--directory--expanded` should be applied to directories, but doesn't mention anything about `tox-tree--directory__label--active`)

**How it could be clearer:**

The issue could have been improved by:

1. **Specifying CSS class expectations**: "The directory element should receive the `tox-tree--directory--expanded` class when expanded, but directory labels should NOT have any active/toggled state classes."

2. **Providing visual mockups or existing code reference**: "Follow the existing LESS styles which expect the `tox-tree--directory--expanded` class on the directory container, not on labels."

3. **Clarifying the implementation pattern**: "Use the Alloy Toggling behavior only on the directory container component and the children container component, not on label buttons."

4. **Including test expectations**: "Labels should never have state-indicating classes like 'active' - only the directory container should have the expanded class."

However, it's reasonable to expect that an implementation should follow framework patterns (using Alloy's Toggling appropriately) and not add unnecessary visual state classes to elements that don't need them. The agent made an assumption that labels should visually indicate their active state, which was incorrect.

---

## Key Failure Pattern

The primary failure pattern is **incorrect use of the Toggling behavior**. The agent added Toggling behavior to directory labels when it should only be on:
1. The directory container (for the `tox-tree--directory--expanded` class)
2. The children container (for showing/hiding children)

This over-application of Toggling behavior caused visual state classes to persist inappropriately, breaking the expected keyboard navigation behavior tests.

The agent's solution works functionally (directories expand/collapse, focus moves), but it adds extra CSS classes that the tests (and likely the visual design) don't expect.

---

## All Test Results

Total: 11 tests
Passed: 10 tests
Failed: 1 test

### Passing Tests:
1. ✓ ReceivingTest
2. ✓ Browser Test: behaviour.ReplacingAndTogglingTest
3. ✓ TogglingAriaTest
4. ✓ Flow Keying Allow Vertical Test
5. ✓ SlidingTest
6. ✓ browser.alloy.behaviour.keying.FlowKeyingTest / Flow Keying Skip Element Test
7. ✓ browser.alloy.behaviour.keying.FlowKeyingTest / TINY-9429: Flow with cycles false...
8. ✓ browser.tinymce.themes.silver.editor.DialogTreeTest - TINY-9614: Tree is navigable using up and down arrow keys...
9. ✓ headless.tinymce.themes.silver.tree.TreeTest - Check initial event state
10. ✓ headless.tinymce.themes.silver.tree.TreeTest - TINY-9614: Basic tree interactions

### Failing Test:
1. ✗ headless.tinymce.themes.silver.tree.TreeTest - TINY-9640: Tree is navigable with keyboard according to a11y recommendations from w3c

# Test Failure Analysis

## Failing Test: TINY-9640: Tree is navigable with keyboard according to a11y recommendations from w3c

### Test Location
`modules/tinymce/src/themes/silver/test/ts/headless/components/tree/TreeTest_oracle.ts:147`

---

## a) Expected Output

At line 176 of the test, after performing the following sequence:
1. Focus on the top-level "Dir" directory label (line 158)
2. Press Right arrow to expand the directory (lines 159-164)
3. Press Right arrow again to move focus to the first child (lines 169-174)

The test expects focus to be on the "Sub dir" directory label (which is a subdirectory inside "Dir").

**Expected focus:**
```html
<div role="button" tabindex="-1"
     class="tox-tree--directory__label tox-trbtn tox-tree--directory__label--visible"
     data-alloy-tabstop="true">
  <!-- This is the "Sub dir" directory label -->
</div>
```

---

## b) Actual Output

**Actual focus:**
```html
<span role="treeitem" tabindex="-1"
      class="tox-tree--leaf__label tox-trbtn tox-tree--leaf__label--visible"
      data-alloy-tabstop="true">
  <!-- This is a leaf label (likely "File 3") -->
</span>
```

The focus moved to a leaf item instead of the subdirectory label. Based on the tree structure in the test, this is likely "File 3" which is a sibling of "Sub dir" rather than the first child.

---

## c) Analysis of Why the Test Fails

### Root Cause

The agent's implementation has a bug in the `getFirstChildItem` helper function (Tree.ts:195-199):

```typescript
const getFirstChildItem = (directoryElem: SugarElement<Element>): Optional<SugarElement<HTMLElement>> =>
  SelectorFind.child<HTMLElement>(directoryElem, '.tox-tree--directory__children').bind((childrenElem) =>
    SelectorFind.child<HTMLElement>(childrenElem, treeItemSelector)  // BUG: uses 'child'
  );
```

The problem is that `SelectorFind.child` only finds **direct children**, not descendants. The DOM structure is:

```
.tox-tree--directory (directoryElem - the "Dir" directory)
  ├─ .tox-tree--directory__label (the label)
  └─ .tox-tree--directory__children (childrenElem)
      ├─ .tox-tree--directory (first child: "Sub dir")
      │   └─ .tox-tree--directory__label--visible (THIS is what we need to find)
      ├─ .tox-tree--leaf__label (second child: "File 3")
      └─ .tox-tree--leaf__label (third child: "File 4")
```

When looking for `treeItemSelector` (which includes `.tox-tree--directory__label--visible`), `SelectorFind.child` looks for direct children of `.tox-tree--directory__children`, which are:
- `.tox-tree--directory` (the subdirectory wrapper)
- `.tox-tree--leaf__label` (File 3)
- `.tox-tree--leaf__label` (File 4)

None of these match the selector! The `.tox-tree--directory__label--visible` is nested inside `.tox-tree--directory`, so it's a grandchild, not a child.

The function likely returns `Optional.none()`, and then the focus handling code may fall back to some default behavior that moves to "File 3" (possibly the next item in the flow).

### Why This Didn't Fail in Other Scenarios

The `getFirstChildItem` function is only called when:
- Right arrow is pressed on an **already expanded** directory
- To move focus to the first child

In basic interactions (like the "TINY-9614: Basic tree interactions" test), directories are typically clicked on, which uses the `action` handler that toggles expansion. The test only exercises the Right arrow key behavior on expanded directories in this specific test.

---

## d) Comparison with Gold Standard Solution

### Agent's Approach
The agent uses a **centralized "special" keying mode** on the tree container:
- Mode: `'special'` (Tree.ts:414)
- Implements custom handlers: `onRight`, `onLeft`, `onDown`, `onUp` (Tree.ts:246-336)
- These handlers manually find elements and call `Focus.focus()` to move focus

### Gold Standard (PR) Approach
The PR uses a **decentralized event-driven approach**:
- Mode: `'flow'` keying (pr_diff.patch:564)
- Adds event handlers directly on **individual labels** (directory and leaf labels)
- Event handlers for Left/Right arrow keys:
  - Stop event propagation (`se.stop()`) when they handle the keys
  - Let the event bubble when they DON'T handle it, allowing flow keying to take over

### Key Difference in Right Arrow on Expanded Directory

**Agent's approach:**
```typescript
// When right arrow on expanded directory (Tree.ts:258-263)
return getFirstChildItem(directoryElem).map((firstChild) => {
  Focus.focus(firstChild);  // Manually focus first child
  return true;
});
```
Problem: `getFirstChildItem` uses `SelectorFind.child` incorrectly.

**Gold standard approach:**
```typescript
// In directory label event handler (pr_diff.patch:409-424)
if (isRightArrowKey || isLeftArrowKey) {
  SelectorFind.ancestor(comp.element, '.tox-tree--directory').each((directoryEle) => {
    comp.getSystem().getByDom(directoryEle).each((directoryComp) => {
      if (!Toggling.isOn(directoryComp) && isRightArrowKey ||
          Toggling.isOn(directoryComp) && isLeftArrowKey) {
        expandChildren(comp);
        se.stop();  // Stop propagation - we handled it
      } else if (isLeftArrowKey && !Toggling.isOn(directoryComp)) {
        // Handle left on collapsed directory
        se.stop();
      }
      // If right on expanded directory: DON'T stop event!
      // Let it bubble so flow keying moves to next item
    });
  });
}
```

The gold standard doesn't explicitly focus the first child. Instead:
1. When right arrow is pressed on an expanded directory, the event handler does NOT stop the event
2. The event bubbles up to the flow keying behavior
3. Flow keying sees the right arrow and moves to the next visible/focusable item
4. The next visible item is naturally the first child (because it has `--visible` class)

This is much simpler and more robust because it relies on the existing flow keying logic rather than reimplementing navigation.

---

## e) How the Test Could Be Fixed

### Option 1: Fix the `getFirstChildItem` function (Minimal Fix)

Change line 198 from:
```typescript
SelectorFind.child<HTMLElement>(childrenElem, treeItemSelector)
```

To:
```typescript
SelectorFind.descendant<HTMLElement>(childrenElem, treeItemSelector)
```

This would find the first descendant (not just direct child) matching the selector, which correctly finds `.tox-tree--directory__label--visible` inside the subdirectory.

### Option 2: Align with Gold Standard Approach (Better Fix)

Completely refactor to match the gold standard:
1. Change from `mode: 'special'` to `mode: 'flow'`
2. Remove the centralized arrow key handlers (`onRight`, `onLeft`, `onDown`, `onUp`)
3. Add event handlers to individual directory and leaf labels
4. Let flow keying handle the Up/Down navigation
5. Have Left/Right handlers on labels stop propagation when they handle the event, but let it bubble when they don't

This approach is more maintainable, aligns with the framework's design patterns, and avoids reimplementing navigation logic.

### Option 3: Use Flow Keying Correctly

Even with `mode: 'special'`, the agent could leverage flow-like behavior by:
1. Not implementing `onRight` on expanded directories
2. Letting the default behavior take over
3. Only implementing the expand/collapse logic

However, this still requires significant refactoring.

---

## f) Requirements Clarity from Issue Description

### Was This Clear?

Looking at `/workdir/issue.txt`:

**Right Arrow behavior (lines 11-16):**
```
- On a closed directory: expand the directory, keep focus on the directory label
- On an open directory: move focus to the first child node
- On a leaf (file) node: do nothing
```

The requirement **is clearly stated**: "On an open directory: move focus to the first child node"

The agent correctly understood this requirement and attempted to implement it. However, the implementation had a bug (using `child` instead of `descendant` selector).

### How Could It Be Clearer?

The issue description could be enhanced with:

1. **DOM Structure Context:**
   ```
   Note: In the tree structure, child items are wrapped in containers:
   - Directory labels are nested inside .tox-tree--directory elements
   - The children container (.tox-tree--directory__children) contains the child directory/leaf wrappers
   - When finding the "first child", you need to find the first label element (which may be nested)
   ```

2. **Implementation Hints:**
   ```
   Consider using flow keying mode with selective event handling on individual labels,
   rather than implementing all navigation logic centrally. This leverages the framework's
   built-in navigation capabilities.
   ```

3. **Test Cases:**
   ```
   The test suite includes a nested directory structure (Dir > Sub dir > Files) to verify
   that right arrow on an expanded directory correctly focuses on subdirectories (not just files).
   ```

However, the core requirement was clear. The failure was an implementation bug, not a misunderstanding of requirements.

---

## Summary of Key Failure Patterns

### 1. Selector Misuse
- **Issue:** Using `SelectorFind.child` when `SelectorFind.descendant` is needed
- **Impact:** Cannot find elements that are nested within wrapper elements
- **Lesson:** Understand the DOM structure and use the appropriate selector method

### 2. Architectural Mismatch
- **Issue:** Using `mode: 'special'` with manual focus management vs. `mode: 'flow'` with selective event handling
- **Impact:** More complex code, harder to maintain, prone to bugs
- **Lesson:** Leverage framework capabilities rather than reimplementing functionality

### 3. Insufficient Testing of Nested Structures
- **Issue:** The basic interaction test passes, but nested directory navigation fails
- **Impact:** Bug only manifests in specific scenarios (right arrow on expanded directory with subdirectory as first child)
- **Lesson:** Test edge cases like nested structures, not just flat hierarchies

### 4. Missing Integration with Existing Patterns
- **Issue:** The gold standard uses established patterns (flow keying + event stoppage)
- **Impact:** Agent's solution diverges from codebase patterns, making it less maintainable
- **Lesson:** Study existing code patterns before implementing new features
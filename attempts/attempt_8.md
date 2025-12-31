# Test Failure Analysis

## Failing Test

**Test Name:** TINY-9640: Tree is navigable with keyboard according to a11y recommendations from w3c
**Location:** modules/tinymce/src/themes/silver/test/ts/headless/components/tree/TreeTest_oracle.ts:176

---

## Test Failure Details

### a) Expected Output

The test expects that after pressing the Right arrow key on an expanded directory ("Dir"), focus should move to the first child item, which is the subdirectory label ("Sub dir").

**Expected focus element:**
```html
<div role="button" tabindex="-1" class="tox-tree--directory__label tox-trbtn tox-tree--directory__label--visible" data-alloy-tabstop="true"></div>
```
(This is the "Sub dir" directory label)

### b) Actual Output

Instead, focus moved to a leaf label (a file item):

**Actual focus element:**
```html
<span role="treeitem" tabindex="-1" class="tox-tree--leaf__label tox-trbtn tox-tree--leaf__label--visible" data-alloy-tabstop="true"></span>
```

### c) Analysis of Why the Test Fails

**Test Sequence:**
1. Focus is on "Dir" label (the top-level directory) - collapsed initially
2. Right arrow is pressed → Directory expands, focus remains on "Dir" label ✓ (PASS)
3. Right arrow is pressed again → Should move focus to first child ("Sub dir" subdirectory) ✗ (FAIL)

**Tree Structure:**
```
Dir (directory)
├─ Sub dir (directory)      ← Expected focus here
│  ├─ File 1 (leaf)
│  └─ File 2 (leaf)
├─ File 3 (leaf)              ← Actual focus here (or File 4)
└─ File 4 (leaf)
```

**Root Cause Analysis:**

The AI agent and PR solution use fundamentally different architectural approaches for handling keyboard navigation:

**PR Solution Architecture (CORRECT):**
1. Tree component uses `mode: 'flow'` for Keying behavior
   - Flow mode automatically handles UP/DOWN arrow keys by moving between visible items based on a selector
   - Simple and reliable for linear navigation
2. LEFT/RIGHT arrow key behaviors are implemented **inside each item** (directory labels and leaf labels)
   - Each directory label has an `AddEventsBehaviour` that listens for keydown events
   - On Right arrow: checks if directory is expanded/collapsed and acts accordingly
   - On Left arrow: checks if directory is expanded/collapsed and acts accordingly
3. Leaf labels also handle LEFT/RIGHT:
   - On Left arrow: find parent directory and focus it
   - On Right arrow: do nothing (consume event)

**AI Agent Architecture (INCORRECT):**
1. Tree component uses `mode: 'special'` for Keying behavior
   - Special mode requires custom handlers for ALL key directions (onUp, onDown, onLeft, onRight, onTab, onShiftTab, etc.)
   - More complex, more error-prone
2. ALL arrow key behaviors are implemented **at the tree level**
   - The tree's `onRight` handler tries to determine what type of item is focused and what to do
   - The tree's `onLeft` handler tries to determine what type of item is focused and what to do
   - The tree's `onDown` and `onUp` handlers manually find next/previous visible items

**The Specific Bug:**

In the AI agent's `onRight` handler, when focus is on an expanded directory, it calls `getFirstChildItem`:

```typescript
const getFirstChildItem = (directoryElem: SugarElement<Element>): Optional<SugarElement<HTMLElement>> =>
  SelectorFind.child<HTMLElement>(directoryElem, '.tox-tree--directory__children').bind((childrenElem) =>
    SelectorFind.child<HTMLElement>(childrenElem, treeItemSelector)  // BUG HERE
  );
```

The problem is with `SelectorFind.child(childrenElem, treeItemSelector)` where:
- `treeItemSelector = '.tox-tree--leaf__label--visible, .tox-tree--directory__label--visible'`
- `SelectorFind.child` only finds **direct children** of an element

**DOM Structure of expanded directory:**
```html
<div class="tox-tree--directory tox-tree--directory--expanded">  <!-- Dir -->
  <div class="tox-tree--directory__label--visible">Dir</div>
  <div class="tox-tree--directory__children">                      <!-- children container -->
    <div class="tox-tree--directory">                              <!-- Sub dir (direct child) -->
      <div class="tox-tree--directory__label--visible">Sub dir</div>  <!-- NOT a direct child of children container -->
      <div class="tox-tree--directory__children">...</div>
    </div>
    <div class="tox-tree--leaf__label--visible">File 3</div>       <!-- IS a direct child -->
    <div class="tox-tree--leaf__label--visible">File 4</div>       <!-- IS a direct child -->
  </div>
</div>
```

When `SelectorFind.child` searches for `.tox-tree--leaf__label--visible, .tox-tree--directory__label--visible` among the **direct children** of `.tox-tree--directory__children`:
- The "Sub dir" **label** is NOT a direct child (it's nested inside the subdirectory container)
- The leaf labels "File 3" and "File 4" **are** direct children
- Result: It finds File 3 or File 4 instead of the subdirectory label!

**Why this bug doesn't exist in the PR solution:**

The PR solution doesn't have this problem because it uses `mode: 'flow'` with a selector. Flow mode uses the Alloy framework's built-in logic for finding next/previous items, which properly handles the selector across all descendants, not just direct children.

Additionally, the PR solution implements RIGHT arrow behavior at the item level:

```typescript
// In renderDirectoryLabel
AddEventsBehaviour.config(directoryLabelEventsId, [
  AlloyEvents.run<EventArgs<KeyboardEvent>>(NativeEvents.keydown(), (comp, se) => {
    const isRightArrowKey = se.event.raw.code === 'ArrowRight';
    const isLeftArrowKey = se.event.raw.code === 'ArrowLeft';

    if (isRightArrowKey && noChildren) {
      se.stop();  // Do nothing on empty directory
    }

    if (isRightArrowKey || isLeftArrowKey) {
      SelectorFind.ancestor(comp.element, '.tox-tree--directory').each((directoryEle) => {
        comp.getSystem().getByDom(directoryEle).each((directoryComp) => {
          if (!Toggling.isOn(directoryComp) && isRightArrowKey || Toggling.isOn(directoryComp) && isLeftArrowKey) {
            expandChildren(comp);  // Expand/collapse
            se.stop();
          } else if (isLeftArrowKey && !Toggling.isOn(directoryComp)) {
            // Move to parent (if collapsed and left pressed)
            SelectorFind.ancestor(directoryComp.element, '.tox-tree--directory').each((parentDirElement) => {
              SelectorFind.child(parentDirElement, '.tox-tree--directory__label').each((parentDirLabelElement) => {
                directoryComp.getSystem().getByDom(parentDirLabelElement).each(Focusing.focus);
              });
            });
            se.stop();
          }
          // else: if expanded directory + right arrow, let flow mode handle moving to next item
        });
      });
    }
  })
])
```

The key insight: When a directory label receives Right arrow AND it's already expanded, the event is NOT stopped (`se.stop()` is not called). This allows the event to bubble up to the Flow keying mode, which then naturally moves focus to the next visible item in DOM order - which will be the first child label!

The flow mode knows about all visible items via the selector `.tox-tree--leaf__label--visible, .tox-tree--directory__label--visible` and moves between them in DOM order.

### d) Comparison with Gold Standard Solution

| Aspect | AI Agent Solution | PR (Gold Standard) Solution |
|--------|-------------------|----------------------------|
| **Keying Mode** | `mode: 'special'` | `mode: 'flow'` |
| **Arrow Key Implementation** | Centralized at tree level with custom handlers | Distributed - each item handles its own LEFT/RIGHT behavior |
| **UP/DOWN Navigation** | Custom `onUp`/`onDown` handlers with manual item finding | Automatic via Flow mode |
| **Code Complexity** | ~250+ lines of helper functions and handlers | ~150 lines, leverages framework capabilities |
| **Architecture** | Custom implementation from scratch | Uses framework's built-in Flow keying with augmentations |
| **Bug Surface** | High - many edge cases to handle manually | Low - framework handles most navigation automatically |

**Specific Implementation Differences:**

1. **Tree-level Keying Config:**

   *Agent (Wrong):*
   ```typescript
   Keying.config({
     mode: 'special',
     onRight,
     onLeft,
     onDown,
     onUp,
     onTab,
     onShiftTab,
     onEnter,
     onSpace,
     onEscape,
     stopSpaceKeyup: true
   })
   ```

   *PR (Correct):*
   ```typescript
   Keying.config({
     mode: 'flow',
     selector: '.tox-tree--leaf__label--visible, .tox-tree--directory__label--visible',
     cycles: false,
   })
   ```

2. **Directory Label Behavior:**

   *Agent:* No event handling at directory label level - all handled at tree level

   *PR:* Directory labels have `AddEventsBehaviour` that handles LEFT/RIGHT arrows:
   - Stops event when appropriate (expanding/collapsing)
   - Lets event bubble when navigation should occur (expanded + right = move to child)
   - Explicitly moves focus to parent on LEFT arrow when needed

3. **Leaf Label Behavior:**

   *Agent:* No event handling at leaf label level

   *PR:* Leaf labels have `AddEventsBehaviour` that handles LEFT/RIGHT arrows:
   - LEFT arrow: explicitly find and focus parent directory
   - RIGHT arrow: stop event (do nothing)

4. **Finding First Child:**

   *Agent:* Explicit `getFirstChildItem` helper with buggy `SelectorFind.child` call

   *PR:* No explicit first child finding - lets Flow mode's natural DOM order navigation handle it

### e) How the Test Could Be Fixed

**Option 1: Use Flow Mode (Best - matches PR solution)**

Change the tree-level Keying config from `mode: 'special'` back to `mode: 'flow'` and move the LEFT/RIGHT arrow key handling into individual directory/leaf labels as the PR does. This is the cleanest solution and matches the intended design.

**Option 2: Fix getFirstChildItem to use descendant (Bandaid fix)**

If keeping the `mode: 'special'` approach, fix the buggy helper:

```typescript
const getFirstChildItem = (directoryElem: SugarElement<Element>): Optional<SugarElement<HTMLElement>> =>
  SelectorFind.child<HTMLElement>(directoryElem, '.tox-tree--directory__children').bind((childrenElem) =>
    SelectorFind.descendant<HTMLElement>(childrenElem, treeItemSelector)  // Changed from child to descendant
  );
```

This would find the first matching element at any depth within the children container, which should return the subdirectory label before any leaf labels (assuming DOM order).

However, this is not recommended because:
1. It doesn't address the fundamental architectural mismatch
2. The agent's code is much more complex than necessary
3. There may be other edge cases not covered by the test suite
4. It doesn't match the PR's cleaner design

**Option 3: Fix by respecting DOM order explicitly**

Another approach would be to first find all children (both directories and leaves) in DOM order, then return the label of the first one:

```typescript
const getFirstChildItem = (directoryElem: SugarElement<Element>): Optional<SugarElement<HTMLElement>> =>
  SelectorFind.child<HTMLElement>(directoryElem, '.tox-tree--directory__children').bind((childrenElem) => {
    // Get all child items in DOM order
    const childItems = SelectorFilter.children(childrenElem, '.tox-tree--directory, .tox-tree--leaf__label--visible');
    if (childItems.length === 0) {
      return Optional.none();
    }

    const firstChild = childItems[0];
    // If it's a directory, find its label
    if (Class.has(firstChild, 'tox-tree--directory')) {
      return SelectorFind.descendant<HTMLElement>(firstChild, '.tox-tree--directory__label--visible');
    }
    // Otherwise it's a leaf label
    return Optional.some(firstChild);
  });
```

But again, this adds complexity where the PR solution avoids it entirely.

### f) Clarity of Requirements from Issue Description

**Was the requirement clear?**

YES, the requirement in `/workdir/issue.txt` was very clear about the expected behavior:

> ### Right Arrow
> - On a closed directory: expand the directory, keep focus on the directory label
> - **On an open directory: move focus to the first child node**
> - On a leaf (file) node: do nothing

The issue explicitly states that pressing Right arrow on an open directory should "move focus to the first child node". The test verifies this with a tree where the first child is a subdirectory.

**How could it be clearer?**

The requirements were already quite clear and comprehensive. The issue provided:
- Clear description of expected behavior for each arrow key
- W3C WAI-ARIA reference for standards compliance
- Specific actions for each tree item type (directory vs leaf)
- Proper terminology (opened/closed, parent/child)

However, these small additions could help prevent similar implementation errors:

1. **Explicit DOM order clarification:**
   ```
   - On an open directory: move focus to the first child node (in DOM order,
     whether that child is a directory or a leaf)
   ```

2. **Example tree structure:**
   ```
   Example: When a tree has this structure:
   - Directory A (expanded) ← focus here, press Right
     - Directory B ← focus moves here (first child, even though it's a directory)
       - File 1
     - File 2
     - File 3
   ```

3. **Implementation guidance:**
   ```
   Implementation note: Consider using flow-based keying modes where appropriate,
   as they handle natural DOM-order navigation automatically.
   ```

4. **Test case description:**
   ```
   Test scenario: The test suite includes a tree where the first child of a
   directory is another directory (nested structure). The navigation must
   correctly handle this case.
   ```

But overall, the issue was well-written. The failure is due to an architectural decision (using `mode: 'special'` instead of `mode: 'flow'`) and a specific implementation bug (using `SelectorFind.child` instead of `SelectorFind.descendant`), not ambiguous requirements.

---

## Summary of Key Failure Patterns

### Primary Issue: Architectural Mismatch

The AI agent chose a fundamentally different architectural approach than the PR solution:
- **Agent:** Centralized keyboard handling with `mode: 'special'` at tree level
- **PR:** Distributed keyboard handling with `mode: 'flow'` + item-level event handlers

### Specific Bug: Incorrect DOM Query

Within the agent's architecture, there's a specific bug in `getFirstChildItem`:
- Uses `SelectorFind.child` which only searches direct children
- Should use `SelectorFind.descendant` to search all descendants
- Causes subdirectory labels (nested deeper in DOM) to be skipped in favor of leaf labels (direct children)

### Impact

This bug breaks W3C accessibility guidelines for tree navigation, specifically:
- **Violated guideline:** "On an open directory: move focus to the first child node"
- **Symptom:** Focus moves to a leaf item instead of the first subdirectory when pressing Right arrow on an expanded directory
- **Severity:** HIGH - Makes nested directory structures difficult/impossible to navigate with keyboard alone

### Code Quality Observations

1. **Complexity:** The agent's solution is significantly more complex (~250 lines) than the PR solution (~150 lines)
2. **Framework Usage:** The PR solution leverages Alloy framework capabilities (Flow mode) effectively, while the agent reimplements functionality
3. **Maintainability:** Distributed event handling (PR) is more maintainable than centralized custom handlers (Agent)
4. **Bug Surface:** More custom code = more opportunities for bugs. The agent's approach has many more edge cases to handle manually.

### Recommended Fix

**Short-term:** Change `SelectorFind.child` to `SelectorFind.descendant` in `getFirstChildItem` function (line ~198 in current implementation).

**Long-term:** Refactor to match PR solution's architecture:
1. Change tree Keying config from `mode: 'special'` to `mode: 'flow'`
2. Remove tree-level arrow key handlers (onRight, onLeft, onUp, onDown)
3. Add item-level event handlers to directory and leaf labels for LEFT/RIGHT arrow keys
4. Let Flow mode handle UP/DOWN navigation automatically
5. Remove unnecessary helper functions (getFirstChildItem, getVisibleTreeItems, findItemIndex, etc.)

This would result in simpler, more maintainable code that's more aligned with framework conventions.
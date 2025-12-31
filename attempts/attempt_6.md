TEST FAILURE ANALYSIS
=====================

## Test: headless.tinymce.themes.silver.tree.TreeTest - TINY-9640: Tree is navigable with keyboard according to a11y recommendations from w3c

### a) Expected Output
The test expects that when pressing the RIGHT arrow key on a leaf node (File 3), focus should remain on that leaf node. According to W3C WAI-ARIA guidelines for tree widgets, the RIGHT arrow on a leaf node should do nothing.

Test code (line 188-195):
```typescript
// Right arrow keydown when focus is on a closed node does nothing.
AlloyTriggers.emitWith(dir.getSystem().getByDom(file3).getOrDie(), NativeEvents.keydown(), {
  raw: {
    code: 'ArrowRight',
    which: Keys.right()
  }
});
FocusTools.isOn('File 3', file3);
```

Expected: Focus remains on "File 3" leaf node after pressing RIGHT arrow.

### b) Actual Output
Error message:
```
Error: File 3
Expected focus: <span role="treeitem" tabindex="-1" class="tox-tree--leaf__label tox-trbtn tox-tree--leaf__label--visible" data-alloy-tabstop="true"></span>
Actual focus: <span role="treeitem" tabindex="-1" class="tox-tree--leaf__label tox-trbtn tox-tree--leaf__label--visible" data-alloy-tabstop="true"></span>
```

The error message shows the expected and actual elements appear identical, but the FocusTools.isOn assertion is failing. This indicates that the focus is not actually on the element `file3` that was captured earlier - it has moved elsewhere but happens to be on another element with the same class/structure.

### c) Analysis of Why the Test Fails

The AI agent solution has a fundamental architectural problem in how it handles keyboard navigation:

**AI Agent Approach:**
- Uses `mode: 'special'` keying with global handlers (`handleRightKey`, `handleLeftKey`, etc.)
- The global handlers only work when they can find a `.tox-tree--directory` ancestor
- When RIGHT arrow is pressed on a leaf node, `handleRightKey` looks for a directory ancestor:
  ```typescript
  const handleRightKey = (treeComp: AlloyComponent): Optional<boolean> =>
    Focus.active().bind((focusedEle) =>
      SelectorFind.ancestor<HTMLElement>(focusedEle, '.tox-tree--directory').bind((directoryEle) => {
  ```
- If the leaf is inside a directory (like File 3 is inside Dir), it finds the directory ancestor and attempts to handle the key press at the directory level
- This causes unexpected behavior - instead of doing nothing on the leaf, it tries to navigate based on directory state

**The Problem:**
The AI agent's implementation doesn't distinguish between:
1. Focus being on a leaf node (where RIGHT/LEFT should stop the event)
2. Focus being on a directory node (where RIGHT/LEFT should expand/collapse or navigate)

When File 3 (a leaf inside an expanded directory) receives RIGHT arrow:
- The handler finds the directory ancestor
- It sees the directory is expanded
- It attempts to move focus to the "first child" using the global visible items list
- This causes focus to move unexpectedly, breaking the W3C guideline that RIGHT arrow on a leaf should do nothing

### d) Comparison with Gold Standard PR Solution

**PR Solution:**
- Uses `mode: 'flow'` keying for basic up/down/left/right navigation
- Adds event handlers **directly** to leaf and directory components using `AddEventsBehaviour`
- Each component handles its own arrow key behavior:

For leaf labels (lines 86-122 in pr_diff.patch):
```typescript
AddEventsBehaviour.config(leafLabelEventsId, [
  AlloyEvents.run<EventArgs<KeyboardEvent>>(NativeEvents.keydown(), (comp, se) => {
    const isLeftArrowKey = se.event.raw.code === 'ArrowLeft';
    const isRightArrowKey = se.event.raw.code === 'ArrowRight';
    if (isLeftArrowKey) {
      // Navigate to parent directory
      SelectorFind.ancestor(comp.element, '.tox-tree--directory').each((dirElement) => {
        // ... focus parent directory label
      });
      se.stop(); // Stop event propagation
    } else if (isRightArrowKey) {
      se.stop(); // Stop event - do nothing, as per W3C guidelines
    }
  })
])
```

For directory labels (lines 186-217 in pr_diff.patch):
```typescript
AddEventsBehaviour.config(directoryLabelEventsId, [
  AlloyEvents.run<EventArgs<KeyboardEvent>>(NativeEvents.keydown(), (comp, se) => {
    const isRightArrowKey = se.event.raw.code === 'ArrowRight';
    const isLeftArrowKey = se.event.raw.code === 'ArrowLeft';
    if (isRightArrowKey && noChildren) {
      se.stop(); // Directory with no children - do nothing
    }
    if (isRightArrowKey || isLeftArrowKey) {
      // Handle expand/collapse/navigation based on directory state
      // ...
    }
  })
])
```

**Key Differences:**

1. **Event Handling Location:**
   - PR: Local event handlers on each component (leaf vs directory handle their own keys)
   - AI Agent: Global handlers at tree level that try to determine context

2. **Keying Mode:**
   - PR: Uses `flow` mode for basic navigation, with local handlers for special keys
   - AI Agent: Uses `special` mode with global handlers for all navigation

3. **Event Stopping:**
   - PR: Explicitly calls `se.stop()` when handling arrow keys to prevent default behavior
   - AI Agent: Returns `Optional<boolean>` but doesn't properly stop events in all cases

4. **Context Awareness:**
   - PR: Each component knows its own type and handles keys appropriately
   - AI Agent: Global handlers must infer context by traversing DOM, leading to ambiguity

5. **W3C Compliance:**
   - PR: RIGHT arrow on leaf calls `se.stop()` - does nothing (correct per W3C)
   - AI Agent: RIGHT arrow on leaf still tries to process through directory logic (incorrect)

### e) How the Test Could Be Fixed

To fix the AI agent solution, you would need to:

1. **Add leaf-specific event handlers:** Just like the PR solution, add `AddEventsBehaviour` config to leaf label rendering with handlers that:
   - Stop RIGHT arrow events (do nothing per W3C)
   - Handle LEFT arrow to navigate to parent directory
   - Call `se.stop()` to prevent event propagation

2. **Remove or fix global handlers:** The global `handleRightKey` and `handleLeftKey` functions should not process events that originate from leaf nodes. They should check if the focused element is a leaf and return `Optional.none()` early.

3. **Consider using flow mode:** The PR uses `flow` mode which is more appropriate for linear navigation, with local event handlers for special behavior. This is cleaner than trying to handle everything in `special` mode.

Example fix for renderLeafLabel:
```typescript
const renderLeafLabel = (leaf: Dialog.Leaf, onLeafAction: OnLeafAction, visible: boolean, backstage: UiFactoryBackstage): SimpleSpec => {
  // ... existing code ...

  return AlloyButton.sketch({
    // ... existing config ...
    buttonBehaviours: Behaviour.derive([
      ...(visible ? [ Tabstopping.config({}) ] : []),
      AddEventsBehaviour.config('leaf-events', [
        AlloyEvents.run(NativeEvents.keydown(), (comp, se) => {
          const isLeftArrowKey = se.event.raw.code === 'ArrowLeft';
          const isRightArrowKey = se.event.raw.code === 'ArrowRight';

          if (isRightArrowKey) {
            // RIGHT on leaf: do nothing per W3C
            se.stop();
          } else if (isLeftArrowKey) {
            // LEFT on leaf: move to parent directory
            SelectorFind.ancestor(comp.element, '.tox-tree--directory').each((dirElement) => {
              comp.getSystem().getByDom(dirElement).each((dirComp) => {
                SelectorFind.child(dirElement, '.tox-tree--directory__label').each((dirLabelElement) => {
                  dirComp.getSystem().getByDom(dirLabelElement).each(Focusing.focus);
                });
              });
            });
            se.stop();
          }
        })
      ])
    ]),
  });
};
```

### f) Clarity of Requirements from Issue Description

**Was this requirement clear?** YES

The issue description at /workdir/issue.txt explicitly states on lines 14-16:

```
### Right Arrow

- On a closed directory: expand the directory, keep focus on the directory label
- On an open directory: move focus to the first child node
- On a leaf (file) node: do nothing
```

The requirement that RIGHT arrow on a leaf node should "do nothing" is crystal clear.

**Could it be clearer?** Only marginally

The issue description is actually quite comprehensive and follows the W3C WAI-ARIA spec closely. The only way to make it clearer would be to:

1. Add explicit test scenarios showing the sequence of operations
2. Clarify that "do nothing" means the event should be stopped and focus should remain on the leaf
3. Mention that leaf and directory nodes need different behavior, suggesting component-level event handling

However, the current description is sufficient for an experienced developer familiar with W3C ARIA patterns. The AI agent's failure appears to be an implementation architecture choice (global handlers vs. local handlers) rather than misunderstanding the requirements.

## Summary of Key Failure Patterns

### 1. Architectural Mismatch
**Problem:** The AI agent chose a global handler approach with `special` keying mode instead of the local handler approach with `flow` keying mode used by the PR.
**Impact:** This makes it difficult to provide different behavior for leaves vs. directories, as the global handlers must infer context from DOM traversal.

### 2. Missing Component-Level Event Handlers
**Problem:** The AI agent didn't add `AddEventsBehaviour` event handlers directly to leaf and directory components.
**Impact:** Without local event handlers, leaf nodes cannot intercept and stop arrow key events before they bubble up to the tree-level handlers.

### 3. Incomplete Event Stopping
**Problem:** The AI agent's handlers return `Optional<boolean>` but don't explicitly stop event propagation in all necessary cases.
**Impact:** Events that should be stopped (like RIGHT on a leaf) continue to propagate and get processed by other handlers, causing unexpected behavior.

### 4. Context Inference Issues
**Problem:** Global handlers try to determine if focus is on a leaf or directory by looking for `.tox-tree--directory` ancestors.
**Impact:** A leaf inside a directory has a directory ancestor, so the logic becomes ambiguous. The handler sees the directory and tries to process the key press at the directory level, even though focus is on a leaf.

### 5. W3C Guideline Compliance
**Problem:** The AI solution doesn't properly implement the W3C requirement that RIGHT arrow on a leaf should "do nothing".
**Impact:** Instead of stopping the event, the implementation attempts to process it through directory logic, causing focus to move unexpectedly.

### Root Cause
The fundamental issue is that the AI agent attempted to implement W3C keyboard navigation using a centralized approach (global tree-level handlers) when the PR's decentralized approach (component-level handlers) is more appropriate for this use case. In a tree widget where different node types (leaf vs. directory) require different keyboard behaviors, having each component handle its own keyboard events is cleaner and less error-prone than trying to infer context from a global handler.


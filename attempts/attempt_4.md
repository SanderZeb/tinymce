# Test Failure Analysis

## Summary

Out of 11 tests, only 1 test failed:
- Test: "TINY-9640: Tree is navigable with keyboard according to a11y recommendations from w3c"
- Location: modules/tinymce/src/themes/silver/test/ts/headless/components/tree/TreeTest_oracle.ts

All other tests passed successfully, indicating that the basic tree functionality and most keyboard navigation works correctly.

---

## Failing Test: TINY-9640: Tree is navigable with keyboard according to a11y recommendations from w3c

### a) Expected Output

The test expects the tree component to support W3C WAI-ARIA keyboard navigation patterns:

1. **Right arrow on collapsed directory**: Should expand the directory and keep focus on the directory label
2. **Right arrow on expanded directory**: Should move focus to the first child node
3. **Down arrow**: Should move focus to the next visible tree node
4. **Right arrow on leaf node**: Should do nothing (stay on the leaf)
5. **Up arrow**: Should move focus to the previous visible tree node
6. **Left arrow on child node**: Should move focus to the parent directory label
7. **Left arrow on expanded directory**: Should collapse the directory and keep focus on the directory label
8. **Left arrow on collapsed directory**: Should do nothing

### b) Actual Output

The test fails with a SyntaxError before completing any assertions:

```
SyntaxError: Element.querySelector: '> .tox-tree--directory__label' is not a valid selector

Stack:
    at one (webpack://root/modules/sugar/src/main/ts/ephox/sugar/api/search/Selectors.ts:46:0)
    at descendant (webpack://root/modules/sugar/src/main/ts/ephox/sugar/api/search/SelectorFind.ts:23:2)
    at __webpack_modules__</getParentDirectoryLabel (webpack://root/modules/tinymce/src/themes/silver/main/ts/ui/dialog/Tree.ts:193:0)
```

The test crashes when attempting to execute left arrow navigation logic, specifically when trying to find the parent directory label.

### c) Analysis of Why the Test Fails

**Root Cause**: Invalid CSS selector syntax in `getParentDirectoryLabel` function.

The AI agent's implementation at line 193 in Tree.ts uses:
```typescript
return SelectorFind.descendant<HTMLElement>(parentDir, '> .tox-tree--directory__label');
```

The problem is that the `>` child combinator is not a valid selector when used as a standalone query. The `>` combinator requires a parent selector on the left side (e.g., `div > span`). When using `querySelector` or `querySelectorAll`, you cannot start a selector with `>`.

The `SelectorFind.descendant` function internally uses `querySelector`, which throws a SyntaxError when given an invalid selector like `'> .tox-tree--directory__label'`.

**Where it fails**: The test fails during the "Left arrow on child node" scenario at line 207 of the test:
```typescript
AlloyTriggers.emitWith(subdirLabel, NativeEvents.keydown(), {
  raw: {
    code: 'ArrowLeft',
    which: Keys.left()
  }
});
```

This triggers the `onLeft` handler in the special keying mode, which calls `getParentDirectoryLabel`, which then attempts to use the invalid selector.

### d) Comparison with Gold Standard Solution (PR Diff)

**AI Agent Solution** (agent_diff.patch, lines 181-207):
```typescript
const getParentDirectoryLabel = (element: SugarElement<Element>): Optional<SugarElement<HTMLElement>> => {
  const isDirectoryLabelElem = SelectorFind.closest(element, '.tox-tree--directory__label').isSome();

  if (isDirectoryLabelElem) {
    return SelectorFind.ancestor<HTMLElement>(element, '.tox-tree--directory').bind((currentDir) => {
      return SelectorFind.ancestor<HTMLElement>(currentDir, '.tox-tree--directory').bind((parentDir) => {
        return SelectorFind.descendant<HTMLElement>(parentDir, '> .tox-tree--directory__label');  // ❌ INVALID SELECTOR
      });
    });
  } else {
    return SelectorFind.ancestor<HTMLElement>(element, '.tox-tree--directory__children').bind((childrenContainer) => {
      return SelectorFind.ancestor<HTMLElement>(childrenContainer, '.tox-tree--directory').bind((parentDir) => {
        return SelectorFind.descendant<HTMLElement>(parentDir, '> .tox-tree--directory__label');  // ❌ INVALID SELECTOR
      });
    });
  }
};
```

**Gold Standard Solution** (pr_diff.patch, lines 244-285):
The PR solution uses a completely different approach and does NOT implement a `getParentDirectoryLabel` helper function at all. Instead, it uses event handlers directly on the leaf and directory labels to handle left/right arrow keys:

For leaf labels (lines 327-344):
```typescript
AddEventsBehaviour.config(leafLabelEventsId, [
  AlloyEvents.run<EventArgs<KeyboardEvent>>(NativeEvents.keydown(), (comp, se) => {
    const isLeftArrowKey = se.event.raw.code === 'ArrowLeft';
    const isRightArrowKey = se.event.raw.code === 'ArrowRight';
    if (isLeftArrowKey) {
      SelectorFind.ancestor(comp.element, '.tox-tree--directory').each((dirElement) => {
        comp.getSystem().getByDom(dirElement).each((dirComp) => {
          SelectorFind.child(dirElement, '.tox-tree--directory__label').each((dirLabelElement) => {
            dirComp.getSystem().getByDom(dirLabelElement).each(Focusing.focus);
          });
        });
      });
      se.stop();
    } else if (isRightArrowKey) {
      se.stop();
    }
  })
])
```

For directory labels (lines 402-423):
```typescript
AddEventsBehaviour.config(directoryLabelEventsId, [
  AlloyEvents.run<EventArgs<KeyboardEvent>>(NativeEvents.keydown(), (comp, se) => {
    const isRightArrowKey = se.event.raw.code === 'ArrowRight';
    const isLeftArrowKey = se.event.raw.code === 'ArrowLeft';
    if (isRightArrowKey && noChildren ) {
      se.stop();
    }
    if (isRightArrowKey || isLeftArrowKey ) {
      SelectorFind.ancestor( comp.element, '.tox-tree--directory').each((directoryEle) => {
        comp.getSystem().getByDom(directoryEle).each((directoryComp) => {
          if (!Toggling.isOn(directoryComp) && isRightArrowKey || Toggling.isOn(directoryComp) && isLeftArrowKey) {
            expandChildren(comp);
            se.stop();
          } else if (isLeftArrowKey && !Toggling.isOn(directoryComp)) {
            SelectorFind.ancestor(directoryComp.element, '.tox-tree--directory').each((parentDirElement) => {
              SelectorFind.child(parentDirElement, '.tox-tree--directory__label').each((parentDirLabelElement) => {
                directoryComp.getSystem().getByDom(parentDirLabelElement).each(Focusing.focus);
              });
            });
            se.stop();
          }
        });
      });
    }
  })
])
```

**Key Differences**:

1. **Architecture**: The AI agent uses a centralized "special" keying mode at the tree level with helper functions, while the PR solution uses distributed event handlers on individual leaf/directory labels with inline logic.

2. **Selector Approach**: The PR solution uses `SelectorFind.child()` instead of `SelectorFind.descendant()` with a `>` combinator. The `child()` method properly handles direct child selection.

3. **Navigation Logic**:
   - AI agent: Implements navigation logic in the tree's keying handlers (`onLeft`, `onRight`, `onUp`, `onDown`)
   - PR solution: Implements left/right navigation in individual component event handlers, leaving up/down to flow keying

4. **Event Stopping**: The PR solution explicitly calls `se.stop()` to prevent default keying behavior, while the AI agent returns `Optional.some(true)` from keying handlers.

5. **Keying Mode**:
   - AI agent: Uses `mode: 'special'` with custom handlers for all arrow keys
   - PR solution: Uses `mode: 'flow'` with custom event handlers for horizontal navigation only

### e) How the Test Could Be Fixed

**Option 1: Fix the selector (Minimal change to AI agent's approach)**

Replace the invalid selector usage with a valid approach. Change line 193 and 203 from:
```typescript
return SelectorFind.descendant<HTMLElement>(parentDir, '> .tox-tree--directory__label');
```

To:
```typescript
return SelectorFind.child<HTMLElement>(parentDir, '.tox-tree--directory__label');
```

The `SelectorFind.child()` method is specifically designed for finding direct children and doesn't require the `>` combinator.

**Option 2: Adopt the PR solution's architecture (Recommended)**

Completely replace the AI agent's approach with the PR solution's architecture:

1. Remove the `getParentDirectoryLabel` and other helper functions
2. Remove the "special" keying mode from the tree level
3. Use "flow" keying mode for up/down navigation
4. Add event handlers to leaf and directory labels for left/right navigation
5. Use `SelectorFind.child()` for finding direct children
6. Explicitly stop event propagation with `se.stop()`

This approach is better because:
- It avoids the selector issue entirely
- It's more maintainable (logic is colocated with components)
- It properly separates concerns (flow keying handles vertical, custom handlers handle horizontal)
- It follows the existing codebase patterns more closely
- It provides better control over event propagation

**Option 3: Use a different selector strategy**

Instead of trying to find the direct child label, find the first label within the parent directory:
```typescript
return SelectorFind.descendant<HTMLElement>(parentDir, '.tox-tree--directory__label').filter((label) => {
  // Ensure this is a direct child by checking if its parent directory is the one we're looking for
  return SelectorFind.ancestor(label, '.tox-tree--directory').exists((dir) => dir.dom === parentDir.dom);
});
```

However, this is more complex and less efficient than using `SelectorFind.child()`.

### f) Issue Description Clarity

**Was this requirement clear from the issue description?**

Yes and No.

**What was clear:**
- The issue description at /workdir/issue.txt clearly specified the W3C WAI-ARIA keyboard navigation requirements
- Expected behaviors for Right Arrow, Left Arrow, Down Arrow, Up Arrow were all documented
- The issue mentioned that arrow key behavior doesn't match standard tree widget patterns

**What was NOT clear:**
- The issue description did not specify the implementation approach (centralized vs. distributed event handling)
- No guidance on whether to use "flow" keying or "special" keying mode
- No explicit mention of which DOM query methods to use or avoid
- The issue didn't mention that the existing codebase uses `SelectorFind.child()` for direct child selection

**How the issue description could be clearer:**

1. **Technical constraints**: Add a section on implementation constraints:
   ```
   ## Implementation Notes
   - Use SelectorFind.child() for direct child queries, not descendant with '>' combinator
   - Maintain flow keying for vertical navigation
   - Add custom event handlers on leaf/directory labels for horizontal navigation
   ```

2. **Architecture guidance**: Specify the architectural pattern:
   ```
   ## Architectural Approach
   - Keep the existing flow keying mode for up/down navigation
   - Add component-level event handlers for left/right navigation
   - Avoid using special keying mode to maintain compatibility with existing patterns
   ```

3. **Code examples**: Provide a small code snippet showing the expected pattern:
   ```typescript
   // Example: Finding a direct child directory label
   SelectorFind.child(parentDir, '.tox-tree--directory__label')
   // NOT: SelectorFind.descendant(parentDir, '> .tox-tree--directory__label')
   ```

4. **Reference to existing patterns**: Point to similar components in the codebase:
   ```
   ## Related Code
   See how keyboard navigation is implemented in [other tree-like components] for reference
   ```

However, it's worth noting that the selector syntax issue is a fundamental JavaScript/DOM API constraint that developers should generally know. The real issue is more about choosing the right API (`child` vs `descendant`) rather than understanding the requirements.

---

## Summary of Key Failure Patterns

### Primary Issue
**Invalid CSS Selector Syntax**: The AI agent attempted to use `'> .tox-tree--directory__label'` as a standalone selector with `SelectorFind.descendant()`, which internally uses `querySelector`. The `>` child combinator cannot start a selector string.

### Architectural Mismatch
The AI agent chose a fundamentally different architecture than the gold standard:
- **AI Agent**: Centralized special keying mode with helper functions
- **PR Solution**: Distributed event handlers with flow keying

This architectural difference cascaded into:
1. Different DOM query patterns
2. Different event handling approaches
3. Different ways of preventing default behavior

### API Misunderstanding
The AI agent didn't recognize that `SelectorFind.child()` is the appropriate method for finding direct children, not `SelectorFind.descendant()` with a child combinator selector.

### Impact
While the architectural approach difference is a valid alternative, the selector syntax error is a critical bug that prevents the keyboard navigation feature from working at all. This is a case where an implementation detail (selector syntax) caused complete feature failure despite the high-level architecture being reasonable.
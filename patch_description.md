# TINY-12004: Normalize tag order of strikethrough/font size

## What's the problem?

So basically, we've got a rendering issue in some browsers when strikethrough gets wrapped around font-size spans. The thing is - when you apply strikethrough outside of a font size element like this: `<s><span style="font-size: 36pt;">text</span></s>`, the strikethrough line doesn't scale with the larger text. It just stays thin, which looks pretty bad.

This happens because browsers draw the strikethrough based on the outer element's font size, not the inner one. Kind of annoying but that's how it works.

## How we fixed it

The solution is to always keep font-size elements on the outside. So instead of having strikethrough wrap the font size, we flip it around - the font size wraps the strikethrough. The correct structure looks like this: `<span style="font-size: 36pt;"><s>text</s></span>`.

This way the strikethrough inherits the correct font size and renders properly.

### What was changed

**Katamari module**
- Added a `findLastIndex` function to `Arr.ts`. It's like `findIndex` but searches backwards from the end of the array.

**New bookmark modules**
We needed a way to preserve the selection when we're restructuring DOM nodes. So two new files were added:
- `NodeStructureBookmark.ts` - creates temporary bookmark spans before we mess with the DOM, then restores the selection after
- `NormalizeBookmarkPoint.ts` - handles normalizing range points to text nodes where possible

**The main normalization logic**
New `NormalizeTagOrder.ts` module does the heavy lifting here. It:
- Looks for font-size altering formats (`fontsize`, `subscript`, `superscript`) and `strikethrough`
- When one of these is applied, it checks if we need to restructure things
- Uses `dom.split()` to extract font-size elements from strikethrough wrappers
- Wraps everything back up in the right order
- Important note: it keeps other formatting like bold, italic, colors intact during the process

**Some refactoring**
- Pulled `applyStyles` and `setElementFormat` out into a separate `ApplyElementFormat.ts` file so we can reuse them
- Added an `isApplyFormat` type guard in `FormatTypes.ts`
- Exported `removeFormatOnElement` from `RemoveFormat.ts` - we need this for stripping formats off elements selectively

**Integration**
The normalization runs in two places:
- In `ApplyFormat.ts` right after format wrappers are created
- In `InsertContentImpl.ts` when content gets pasted or inserted - gotta handle that too

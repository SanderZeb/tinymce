# Regression Test Rationale

This document explains why certain existing tests were included as `_oracle` regression tests for the TINY-12004 strikethrough/font-size tag order normalization fix.

## FormatEmptyLineTest_oracle.ts

This file tests how inline formats (including strikethrough) are serialized when applied to empty lines and mixed with other formatting. Since the fix changes how strikethrough elements are ordered relative to font-size spans, we need to verify that strikethrough serialization on empty lines still works correctly after the DOM restructuring changes.

## DefaultFormatsWithSchemaTest_oracle.ts

Tests strikethrough format behavior across different HTML schemas - specifically whether strikethrough uses the `<s>` tag or a `<span>` with `text-decoration: line-through`. The fix handles both representations, so we need to ensure schema-specific strikethrough handling isn't broken by the normalization logic.

## TextDecorationColorTest_oracle.ts

Tests the interaction between `text-decoration: line-through` styles and color formatting. The fix specifically manipulates `text-decoration` styles when restructuring elements, so this test ensures we don't accidentally break the merging logic in `RemoveFormat.ts` that handles combined strikethrough and color styles.

## FormatterRemoveTest_oracle.ts

Tests the removal of inline formats including font-size spans. Since the fix modifies how `removeFormatOnElement` works and exports a new function from `RemoveFormat.ts`, these tests verify that removing formats still functions correctly after the refactoring - especially when font-size and strikethrough are combined.

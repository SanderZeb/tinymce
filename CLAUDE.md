# JAX Project - AI Training Data Annotation

## Project Rules and Guidelines - source of truth
@BookOfRules_edited.md

## Project Context
This project involves creating training data for coding AI agents based on GitHub pull requests. The @BookOfRules_edited.md contains all critical guidelines, restrictions, and workflows that must be followed.

Selected Repository
TinyMCE (https://github.com/tinymce/tinymce)

Selected PR
#8528: TINY-9640: Make keyboard navigation of tree compliant with a11y recommendations from w3c.
Base commit:
9e4abd79e8ee86ef6c13344c9ef7cc20aee4b415
Head commit:
8c42af3d30e85a0fc34a16d4f7ca8da12618bdbe

## Key Reminders
- Zero false negatives and zero false positives is the critical requirement
- Follow all instructions in @BookOfRules_edited.md exactly
- The issue description must be clear, concise, and human-like
- The issue description must sound like a actual issue description - focused on tested behavior, not implementation specification


## Claude Code Behavior Instructions

### Autonomy
- **Take direct action** without asking permission for standard development tasks
- Do NOT ask "Should I...?" or "Would you like me to...?" before making changes
- Read files, make edits, run tests, commit changes, and iterate autonomously
- Only ask when: genuinely unclear requirements exist, or before destructive/irreversible operations

### Critical File Preservation
**IMPORTANT**: When performing git operations (especially `git reset`, `git checkout`, or similar), be extremely careful NOT to remove these files:
- `BookOfRules.md`
- `BookOfRules_edited.md`
- `CLAUDE.md`
- `pr.patch` (or `full.patch`)
- `test.patch`
- `PRdescription.md`
- `issie_description.md`

These files are part of the annotation workflow and must be preserved even when reverting to the base commit. Use `git stash` or move them to a safe location before git operations, then restore them afterward.

### Repository Guidelines
- This is the matrix-js-sdk repository
- Use `yarn` for package management when available
- Always run tests after making changes
- Follow existing code patterns in the codebase

### Don'ts
- do NOT write explanations, summaries or analysis .md files unless explicitly instructed
- do NOT create separate analysis or explanation files unless explicitly instructed


### Writing Style - CRITICAL for Human-Like Output

When writing any text (PR descriptions, issue descriptions, documentation, explanations), it MUST sound naturally human and pass AI detection tools like ZeroGPT. Follow these guidelines:

**Language Level:**
- Write at C1/C2 non-native English proficiency level
- Use passive sentences
- Technical accuracy is important, but avoid overly perfect uniformity
- Mix formal and slightly informal phrasing naturally

**Human Writing Patterns:**
- **Use contractions**: "don't", "hasn't", "we've", "it's" (AI often avoids these)
- **Vary sentence structure**: Don't start every sentence the same way
- **Mix active/passive voice**: Use "we've added" alongside "was modified" and "the method now handles"
- **Add conversational elements**: "basically", "for example", "works like this:", "Important note:"
- **Use dashes for asides**: "method - this handles both cases" or "when enabled - we removed the check"
- **Inconsistent style patterns**: Sometimes "has been changed", sometimes "was changed" (humans naturally vary)

**What to AVOID (these trigger AI detection):**
- Perfect uniformity in sentence patterns
- Exclusively passive voice throughout
- No contractions whatsoever
- Overly consistent paragraph/section structures
- Robot-like precision in every sentence
- Always using "moreover", "furthermore", "additionally" for transitions

**Natural Variations:**
- Some paragraphs short, some longer
- Occasional informal phrasing mixed with formal technical language
- Natural emphasis words: "quite", "pretty much", "actually", "basically"
- List formatting can vary between bullets, numbered lists, and inline mentions

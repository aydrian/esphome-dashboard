# Kimi K2.5 Turbo Model Constraints

## File Write Limitations

When writing or editing files, never output more than 200 lines in a single file write operation. Break larger files into multiple sequential write/append operations.

**Why:** The Kimi K2.5 Turbo model has a 200-line output limit per tool call. Attempting to write more than 200 lines in a single operation will result in truncated or failed writes.

**How to apply:**
- For files under 200 lines: use a single Write or Edit operation
- For files over 200 lines: break into multiple sequential writes, appending content in chunks of 200 lines or fewer
- When editing large files, make targeted edits rather than rewriting entire sections

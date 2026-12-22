---
name: done
description: Finish feature work in endless. Update docs, commit, push, and check the todo row in onelog.
---
# Done

1. **Read the CI run** of the pushed work (it runs clippy and the tests). Fix
   any errors or warnings before proceeding. Never compile on this PC.
2. **Identify changed files**: Run `git diff --name-only` and
   `git diff --cached --name-only` to see what changed.
3. **Read docs/README.md**: Find which architecture doc(s) cover the changed
   systems. Use the System Map and File Map to match changed files to docs.
4. **Update architecture docs**: For each relevant doc in docs/:
   - Read the current doc and the changed source code
   - Update the doc to match the new code (data flow, components, known
     issues, ratings)
   - If a new system was added, create a new doc and add it to the
     docs/README.md index
5. **Commit and push**: Commit only the files you changed (source + docs),
   with a concise lowercase message, and push at once.
6. **Check the todo row**: `todo_check` the row on the `endless` page in
   onelog, with its proof in its Done when. There is no changelog file.

Rules:
- Don't update docs that aren't affected by the code changes
- Don't add content to docs that isn't in the code. Docs reflect reality
- If a known issue was fixed, remove it from the doc and from docs/README.md
  aggregate list
- If a new known issue was discovered, add it
- Adjust ratings if the change improved or degraded the system

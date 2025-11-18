**Setup Instructions:**

Create a PowerShell script and a Cursor rule to automate git commits with version increment.

**Requirements:**
1. Create a PowerShell script (`git-commit.ps1`) that:
   - Commits changes with standardized format: `type(Module): Brief description` (max 30 words)
   - Supports commit types: feat, fix, refactor, perf, docs, chore, test, style
   - When run with `-v` flag, increments the patch version (x in 3.5.x format) in `common.props` before committing
   - Auto-detects module name from repository directory name (or allows override via parameter)
   - Validates commit message length (max 30 words)
   - Provides interactive prompts if type/message not provided
   - Only commits if there are changes

2. Create a `.cursorrules` file that:
   - When user says "git commit", runs the script to commit changes
   - When user says "git commit -v" or "git commit -Version", runs the script with version increment flag
   - Documents the commit message format and types

**Key Features:**
- Version increment only affects the patch version (e.g., 3.5.15 → 3.5.16)
- Version file should be `common.props` in the project root
- Script should handle single repository (no submodules)
- Module name defaults to repository directory name
- Script should provide colored output and clear feedback

**Expected Behavior:**
- `git commit` → Prompts for type and message, then commits
- `git commit -v` → Increments version in common.props, then prompts for type and message, then commits
- Script should exit gracefully if no changes found
- Script should validate inputs and provide helpful error messages

Please create the PowerShell script and Cursor rules file to implement this functionality.

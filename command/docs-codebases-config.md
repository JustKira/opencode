
---
description: Add or Update the linked codebases to the latest version
agent: build
---

# Add or Update Command

This command updates or add missing linked codebases found at `~/.config/opencode/codebases-for-agent.yml`. It ensures local source code references are synchronized with upstream repositories.

## Instructions

1. Read the Codebases configuration found at by Running `cat ~/.config/opencode/codebases-for-agent.yml`.
   The structure is as follows:

   ```yml
   codebases:
       <name_of_codebase>:
           path: /path/to/the/repo # Destination path for the local copy
           repo: http://repo.com/path/to/git # Remote Git URL
           branch: main # Remote Branch
           special_instruction: "..." 
   ```

2. For each codebase entry, check if the `path` already exists locally.

3. **If the path does NOT exist (New Install):**
   Clone the repository using a shallow copy (latest commit only) to save space and time:
   ```bash
   git clone --depth 1 --branch <branch> <repo> <path>
   ```

4. **If the path ALREADY exists (Update):**
   Navigate to the directory and pull the latest changes:
   ```bash
   cd <path> && git pull origin <branch>
   ```
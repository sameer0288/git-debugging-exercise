# Task 1: Inspect the History

After inspecting the commit history using `git log --all --oneline --stat`, I identified the 3 requested issues:

1. **Commit with mixed unrelated changes**: 
   Commit `2ee27fac6803b9010fb5fb0393b0bd6fa27ddaab` ("quick fix") bundles distinct changes across `README.md`, `config.txt`, and `notes.txt` into a single commit.

2. **Commit with incorrect content**: 
   Commit `4a0530fbace2d5d73b9a36ee8ae29a941634178e` ("refactor: Update todo list with progress") mistakenly adds the line "This line should not be here - it was added by mistake." into `todo.txt`.

3. **Commit with sensitive information**: 
   Commit `f6cd2274dc58b363d901c6b1dc294e43f4aef296` ("feat: Add configuration file") contains a hardcoded API key inside the newly tracked `secrets.txt` file (`API_KEY=[REDACTED]`).

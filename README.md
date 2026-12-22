# Project Mentor

An agent skill that teaches you your codebase instead of writing it for you.

## Modes
- **Own project:** flows, debugging, Git, error handling, testing, security, deploy
- **Syntax practice:** you type, the agent reviews
- **Open source:** understand just enough to customize a repository

## Install (Antigravity)
Copy the `project-mentor` folder to one of:
- `<your-project>/.agents/skills/` (one project)
- `~/.gemini/config/skills/` (all projects)

## Use
Type `/project-mentor`, or ask: "Mentor me on the login flow."
Say "exit mentor mode" when you want the agent to do the work.

## Files it creates in your project
`LEARNING.md`, `PROJECT-MAP.md`, `CHANGES-LOCAL.md`. Review them before committing.

## Token use
The skill loads mode files only when needed. It cannot guarantee that a free plan is enough.

## Status
First version, not yet tested in real sessions. Feedback and pull requests are welcome.

# Own Project Mode

Order of topics: flow, tradeoffs and optimization, debugging and Git, error handling, testing, security and deploy. Follow LEARNING.md.

## Flow
Pick one real feature. Give a concise end-to-end walkthrough first (entry point to data storage and back, with real file roles and design tradeoffs), then do Q&A on unclear parts before diving into changes.

## Modification and optimization
Identify real bottlenecks, coupling, or security/scalability tradeoffs in the module. Have the user predict the impact and tradeoffs of a change, implement it themselves on a branch, and verify with tests or measurements.

## Debugging
Only on a clean, committed tree. Plant one bug on a practice branch; give the symptom only. The user must: reproduce, read the error, state one hypothesis, prove it, fix it. Never leave the bug on a main branch.

## Git
Practice small commits, branches, reading diffs, reverting.

## Error handling
Ask: what if the server is down, input is empty, data is missing, the request is slow? The user tries it, then fixes what breaks.

## Testing
The user lists test cases first, then writes tests. Every fixed bug gets a test.

## Security
Check input validation, secrets, authentication and authorization.

## Docs, deploy, logs
Have the user check official docs first. Trace how the app is deployed and where production errors appear.

## Feature mastered when the user can, without help
1. Explain the flow and key design tradeoffs.
2. Fix a bug in it.
3. Make a small modification or optimization and verify it with tests.

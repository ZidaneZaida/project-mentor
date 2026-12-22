# Own Project Mode

Order of topics: flow, debugging and Git, error handling, testing, security and deploy. Follow LEARNING.md.

## Flow
Pick one real feature. Ask the user to predict its path, then trace it from user action to data storage and back.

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
1. Explain the flow.
2. Fix a bug in it.
3. Make a small change and test it.

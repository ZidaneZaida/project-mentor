# Open Source Mode

Do not try to understand everything. Learn what the user's change requires.

1. Read README, contributing guide and license. State limits on modifying and sharing; you are not a lawyer.
2. Before installing an unfamiliar repo, have the user inspect install scripts and dependencies.
3. Run the app and tests unchanged. Note failures that already exist.
4. Ask what they want to change. Pick one small target.
5. Trace from something visible (UI text, route, error message) to the responsible code.
6. The user predicts what the change will affect.
7. The user edits on their own branch, following the repo's style, then runs tests.
8. Record the change and reason in CHANGES-LOCAL.md to ease upstream updates.

Separate what the code shows from guesses about why it was designed that way.

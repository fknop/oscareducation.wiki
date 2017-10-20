# Branching

TODO.

# Commits

Commit the smallest amount of work possible. Don't commit 2 features or 2 fixes in the same commit. Use a correct commit message following this convention:


Here is the labels that are used for the commits. Always start your commit by one of this label followed by the message.

* `ci` for continuous integration
* `fix` for a fix
* `feat` for a feature
* `style` for a style change (css or html style change)
* `docs` if there is just a documentation change
* `test` if there is just a test change

If you don't find your label, ask or use `misc` if it really doesn't fit any categories.


Examples: 
* `feat: add initial messaging system`
* `docs: handleDeleteRequest function`

Do/don't:
* Don't use past tense on your commit message. Don't "added", do "add"
* Don't start your message with an uppercase
* If your commit message is too long, consider moving parts of your message to the commit description


## Closing issues

Don't forget to closes issues with your commit message if your commit fix/implement that issue. Add `Closes #issuenumber.` at the end of your message.

# Pull requests

All the push to master will be done by pull request to avoid having an unstable master branch. Pull request will need to pass the continuous integration (TravisCI) and coverage test (coveralls) to be merged. For each pull request, one reviewer or two reviewers will need to review the code and ask for changes if needed.


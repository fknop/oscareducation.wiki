# Branching

Like the commits below, a branch should contain the smallest amount of work possible, a feature, or a fix. Each branch should be deleted after the pull request has been submited. 

Name your branches with meaningful names like `fix-html-form` or `feat-urls` or `feat-message-models`. Once you're done working on your branch, add a pull request on GitHub, it will be tested against continuous integration. You also need to add a reviewer (and always add fknop). The reviewer may ask for changes on your PR. You can keep pushing on your branch and it will be added automatically to the open PR and the review process will continue.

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
* Don't end with a dot `.`


## Closing issues

Don't forget to closes issues with your commit message if your commit fix/implement that issue. Add `Closes #issuenumber.` at the end of your message.

# Pull requests

All the push to master will be done by pull request to avoid having an unstable master branch. Pull request will need to pass the continuous integration (TravisCI) and coverage test (coveralls) to be merged. For each pull request, one reviewer or two reviewers will need to review the code and ask for changes if needed.


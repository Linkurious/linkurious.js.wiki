First, always create [new issues](/Linkurious/sigma.js/issues) when you report new bugs.

Where to provide a fix depends on where the source code is located. Please follow the [Sigma.js contributing policy](https://github.com/Linkurious/sigma.js/blob/linkurious-version/CONTRIBUTING.draft.md).

### I want to patch `src/`

1. Create a new branch from `master`.
- Create a PR to [jacomyal/sigma.js/master](/jacomyal/sigma.js).
- Create a PR to [Linkurious/sigma.js/develop](/Linkurious/sigma.js) to integrate the fix quickly (**NOT RECOMMENDED**).
- Delete the new branch once the PR is merged into [jacomyal/sigma.js](/jacomyal/sigma.js).
- Close the related issue.

### I want to patch a plugin

1. Create a branch from `develop` and reference the issue in the name, e.g. `fix/123-filter` if the issue has id 123. 
- Edit the soure code.
- Run `grunt test && grunt build`, make sure everything goes well.
- Commit, push changes to the remote branch and create a pull request to `develop`.
- The reviewer will merge the branch into the `develop` branch.
- Close the related issue.

Notice that you should **never** fix the branch `develop` directly.
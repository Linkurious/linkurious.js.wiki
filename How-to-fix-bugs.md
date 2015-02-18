First, always create [new issues](/Linkurious/sigma.js/issues) when you report new bugs.

Where to provide a fix depends on where the source code is located. Please follow the [Sigma.js contributing policy](https://github.com/Linkurious/sigma.js/blob/linkurious-version/CONTRIBUTING.draft.md).

### I want to patch `src/`

1. Create a new branch from `master`.
- Create a PR to [jacomyal/sigma.js](/jacomyal/sigma.js).
- Create a PR to [Linkurious/sigma.js](/Linkurious/sigma.js) to integrate the fix quickly (**NOT RECOMMENDED**).
- Delete the new branch once the PR is merged into [jacomyal/sigma.js](/jacomyal/sigma.js).
- Close the related issue.

### I want to patch a plugin available in jacomyal/sigma.js

1. Create a new branch from `master`.
- Create a PR to [jacomyal/sigma.js](/jacomyal/sigma.js).
- Create a PR to [Linkurious/sigma.js](/Linkurious/sigma.js) to integrate the fix quickly.
- Delete the new branch once the PR is merged into [jacomyal/sigma.js](/jacomyal/sigma.js).
- Close the related issue.

### I want to patch a plugin available in Linkurious/sigma.js only

1. Edit the soure code in the plugin branch, e.g. [plugin/filter](https://github.com/Linkurious/sigma.js/tree/plugin/filter).
- Run `grunt test && grunt build`, make sure everything goes well.
- Commit and push changes to the remote branch.
- Merge the branch into the plugin branch.
- The reviewer will merge the branch into the `linkurious-version` branch.
- Close the related issue.

Notice that you should **never** fix `linkurious-version` directly.
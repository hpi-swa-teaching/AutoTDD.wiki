This repository also includes a [GitHub Action](https://github.com/actions) used for automating Github Releases. It queries information from the latest commit message. It is split at double-newlines to distinguish tag, title and description of the release to be created.

It is currently embedded into a workflow which creates a GitHub release upon a push on the _dev-release_ branch.
To create a release, create a commit on the _dev-release_ branch with `git commit -m "TAG" -m "TITLE" -m "DESCRIPTION"`. (Please avoid special characters and escape sequences in your input)
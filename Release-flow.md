Release flow

- Update the version in package.json and package-lock.json, and add release notes under that version in CHANGELOG.md.
- Open a PR to main. CI runs npm ci, npm test, and npm pack --dry-run.
- Merge to main. 
The release workflow runs when package.json changes, repeats the checks, publishes the version to npm if it isn’t already published, then creates a GitHub release tagged v<version> with generated notes. See release_package.yml.
- Check the workflow run and confirm the package and GitHub release are available.
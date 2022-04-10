Currently, due to npm not updating package-lock.json files for the local monorepo package, we perform a manually controlled release.

Steps to perform at repository root:

* pull latest master
* clean, build and test the repository before release as always
* `npx lerna version <patch|minor|major> --force-publish --no-push --no-git-tag-version`
* `git clean -fdx` (important to remove all node_modules)
* `rm package-lock.json`
* `npm i` (will regenerate the package-lock)
* `git commit -m <NEW VERSION>` (e.g. v4.10.0)
* `git tag <NEW VERSION>` (e.g. v4.10.0)
* `git push && git push --tags`

> Thanks to Stylable for the inspiration
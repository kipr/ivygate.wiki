(only applicable to maintainers)

Currently, `ivygate` is not published as a package to a public registry. Instead, dependent projects like [`kipr/Simulator`](https://github.com/kipr/Simulator) refer to `ivygate` directly from GitHub using a specific tagged version, like `v0.1.0`.

To "publish" a new version of `ivygate`:

1. Increment the version in `package.json`, ideally following [semantic versioning](https://semver.org/) rules.
2. Create a new git tag with the appropriate version:
   ```
   git tag -a v1.2.3 -m "Release tag for v1.2.3"
   ```
   and push the tag:
   ```
   git push --tags
   ```
3. (optional but recommended) Create a new GitHub release from the [`ivygate` releases page](https://github.com/kipr/ivygate/releases) associated with the newly created tag.

To update the `ivygate` version in dependent projects like `Simulator`, modify the `ivygate` entry in the dependent project's `package.json` to use the new version.
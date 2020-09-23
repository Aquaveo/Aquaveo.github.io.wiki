Each library in the Aquaveo organization should adhere to the following branch practices:

- All development should occur in feature branches and then merged to the `master` branch. 
  - Avoid using branch names such as `dev`, `bugfixes` or other generic names. Use meaningful names that show the purpose of the branch (e.g.: `bug-18014`, `insert_levee`, `alan-will-give-you-a-dollar-if-you-read-this`).
- The version in the master branch will be the next **minor** version that doesn't have its own branch.
  - When breaking changes are merged into the `master` branch for the first time, the version should be updated to the next **major** version.
- When you need to tag a new `minor` or `major` version, create a new release branch with the naming convention `release-X.Y`, where `X` is the major version and `Y` is the minor version.
# Welcome to the SpiderSilk wiki!

## Versioning Strategy:

### Versioning format:

[major].[minor].[patch][-SNAPSHOT]

### CI Config
only master, dev and bugfix/* branches will be added to the CI.

### Branching
dev branch will always have snapshot version

master branch will always have locked version

feature and platform branches will always follow the current version in the dev branch

For releasing a new major or minor version:
- a new release branch will be created off of dev
- The snapshot will be removed from the version
- If necessary, few bugfixes will be applied
- A new tag will be created for the current locked version
- The release branch will be merged into master
- A new snapshot version will be created
- the release version will be merged into dev
- The release branch will be removed

For releasing a new bugfix (bugfixes can only be applied on the released versions):
- a new bugfix branch will be created off of the affected released version
- the patch version will be incremented
- the bugfix commit will be applied
- A new tag will be created for the current patched version
- the changes will be pushed
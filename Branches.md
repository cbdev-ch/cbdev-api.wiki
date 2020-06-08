# Overview
* **master** - the productive base branch
* **hotfix-[version]** - hotfixes for master
* **development** - development branch for testing
* **feature/[name]** - feature development branches

*_[variable] are placeholders_

# Workflows
## Feature Development
feature -> development

Features should be developed on their corresponding feature branch. After a feature is complete it should be pushed onto the development branch for further testing.

## Release
development -> master

After the feature(s) on the development branch are ready for release, they should be pushed onto the master branch.

## Hotfix
hotfix -> master

When bugs occure on the master (productive) branch, hotfixes should be made on the version specific hotfix branch.
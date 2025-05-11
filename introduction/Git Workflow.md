# Use of _branches_ and commit procedures.

<br />

```mermaid
%% A Git workflow diagram showing the commit process
gitGraph
    commit id: "Initial commit"
    branch dev
    checkout dev
    commit id: "Setup dev branch"
    branch feature/my-new-feature
    checkout feature/my-new-feature
    commit id: "Add new feature"
    commit id: "Improve feature"
    checkout dev
    commit id: "Hotfix in dev branch"
    merge feature/my-new-feature id: "Merge feature into dev"
    commit id: "Release new feature"
    checkout main
    merge dev id: "Merge dev into main (PR)"
    commit id: "Production release"
```

<br />

This guide explains the workflow for developing new _features_, testing them in a `dev` environment (in the cloud), and the _merge_ process to `main` once all tests have been successfully completed.

---

<br /><br />

## Content

**1.** [**Process Description**](#1-process-description)  
* 1.1 [Objectives](#11-objectives)  
* 1.2 [Workflow](#12-workflow)  
* 1.3 [Points of Attention](#13-points-of-attention)

**2.** [**Git Workflow Commands**](#2-git-workflow-commands)  
* 2.1 [Working on a New Feature or Hotfix](#21-working-on-a-new-feature-or-hotfix)  
* 2.2 [Merging the feature into the dev branch](#22-merging-the-feature-into-the-dev-branch)  
* 2.3 [Pushing the dev changes to main](#23-pushing-the-dev-changes-to-main)

**3.** [**Best Practices**](#3-best-practices)  
* 3.1 [Features](#31-features)  
* 3.2 [Commits](#32-commits)  
  * 3.2.1 [Commit Formatting](#321-commit-formatting)  
  * 3.2.2 [Example](#322-example)  
  * 3.2.3 [Types of Commit Messages](#323-types-of-commit-messages)  
  * 3.2.4 [Commit Emojis](#324-commit-emojis)

<br /><br />

## 1. Process Description

### 1.1 Objectives

To develop new functionalities and improve existing code, it is essential to have a **risk-free** environment to work in. This requires the implementation of policies that mitigate all potential risks that could affect everything from the customer experience to the product's overall performance.

### 1.2 Workflow

To implement improvements and changes in the code, follow this workflow:

* Create a feature branch for a **single** desired functionality.
* Develop the functionality locally, making regular git updates.
* Write tests to verify the proper functioning of the feature, along with existing tests, to ensure that other parts of the code remain unaffected.
* Once the functionality is ready, make sure the code is organized and well-written (refactor if necessary).
* Then, merge it into the `dev` branch.
* It is important to test the new version in `dev` for a suitable period to check for any issues before creating a pull request for `main`.

For the feature to be implemented in `main`, it must be approved by an administrator.

### 1.3 Points of Attention

* Always try to keep the `dev` branch as close as possible to `main`.
* If a feature directly affects a specific area or member of the organization, ensure that the relevant team is aware and kept up to date with the changes.
* With every new feature developed, don’t forget to add or update the related documentation, as well as write new tests to ensure its functionality.

<br /><br />

## 2. Git Workflow Commands

### 2.1 Working on a New Feature or Hotfix

Create a `feature` branch from the `dev` branch:

```bash
git checkout dev
git checkout -b feature/my-new-feature
```

While working on the code, stage and commit your changes:

```bash
git add .
git commit -m "Implement new feature"
git push origin feature/my-new-feature
```

### 2.2 Merging the feature into the dev branch

When the feature is ready, merge it into the `dev` branch for testing:

```bash
git checkout dev
git pull origin dev  # Ensure the latest updates
git merge feature/my-new-feature
git push origin dev
```

Perform all the necessary tests on the development branch.

### 2.3 Pushing the dev changes to main

Once all tests on the `dev` branch are completed, it's time to create a pull request for `main`:

* Open a pull request to merge the changes into the `main` branch.
* Be sure to detail all the changes made.
* Request an administrator to review the pull request.

<br /><br />

## 3. Best Practices

### 3.1 Features

* New feature branches should be named `feature/{new-feature}`, where _new-feature_ is the name of the feature in *English*.
* Most tests should be run locally, though it's also acceptable to push code with minor issues to a feature branch. Avoid pushing messy code, even on a feature branch.
* Before merging into `dev`, the code must be fully tested on your local machine, ensuring there are no evident errors and that it builds correctly.
* Once on the `dev` branch, test the dashboard thoroughly as a regular user would. If no issues are detected and the feature is perfectly implemented, a pull request should be created for `main`.

### 3.2 Commits

* Always run local tests and commit each successful step as frequently as possible.
* The commit messages `git commit -m "{message}"` should be informative and in *English*, following the format specified below. It is recommended to include a related [emoji](#324-commit-emojis) if possible.

#### 3.2.1 Commit Formatting

Commit format: `<emoji_type> <commit_type>(<scope>): <subject>. <issue_reference>`

#### 3.2.2 Example
```
:sparkles: feat(Component): Add a new feature. Closes: #
^--------^ ^--^ ^-------^   ^---------------^  ^------^
|          |    |           |                  |
|          |    |           |                  +--> (Optional) Issue reference: if the commit closes or fixes an issue
|          |    |           |
|          |    |           +---------------------> Commit summary
|          |    |
|          |    +---------------------------------> (Optional) Commit scope in the project
|          |
|          +--------------------------------------> Commit type: feat, fix, docs, refactor, test, style, chore, build, perf or ci
|
+-------------------------------------------------> (Optional) Emoji type.
```

**The commit message will be:**

> feat: Add a new feature

**With optional features—emoji, scope, and issue reference:**

> :sparkles: feat(Component): Add a new feature. Closes: #..

#### 3.2.3 Types of Commit Messages

- **feat**: introduction of a new functionality to the codebase
- **fix**: bug fix in the codebase
- **docs**: addition or update of documentation
- **refactor**: refactoring of production code
- **build/conf**: changes related to the build system (scripts, configurations) or dependency packages
- **test**: addition of tests (without altering production code)
- **ci**: changes related to continuous integration and deployment
- **style**: improvements in code formatting/structure (like omitting semicolons without affecting production code)
- **chore**: updating tasks such as grunt-related actions (without affecting production code)
- **perf**: changes related to performance improvements while maintaining backward compatibility

#### 3.2.4 Commit Emojis

| Commit Type                           | Emoji                                         |
|:--------------------------------------|:----------------------------------------------|
| Initial commit                        | :tada: `:tada:`                               |
| Version tag                           | :bookmark: `:bookmark:`                       |
| New feature                           | :sparkles: `:sparkles:`                       |
| Bug fix                               | :bug: `:bug:`                                 |
| Metadata                              | :card_index: `:card_index:`                   |
| Documentation                         | :books: `:books:`                             |
| Documenting source code               | :bulb: `:bulb:`                               |
| Performance                           | :racehorse: `:racehorse:`                     |
| Style / Aesthetic                     | :lipstick: `:lipstick:`                       |
| Tests                                 | :rotating_light: `:rotating_light:`           |
| Adding a test                         | :white_check_mark: `:white_check_mark:`       |
| Making a test pass                    | :heavy_check_mark: `:heavy_check_mark:`       |
| General update                        | :zap: `:zap:`                                 |
| Improving format/structure            | :art: `:art:`                                 |
| Refactoring code                      | :hammer: `:hammer:`                           |
| Removing code/files                   | :fire: `:fire:`                               |
| Continuous integration                | :green_heart: `:green_heart:`                 |
| Security                              | :lock: `:lock:`                               |
| Updating dependencies                 | :arrow_up: `:arrow_up:`                       |
| Downgrading dependencies              | :arrow_down: `:arrow_down:`                   |
| Lint                                  | :shirt: `:shirt:`                             |
| Translation                           | :alien: `:alien:`                             |
| Text                                  | :pencil: `:pencil:`                           |
| Critical fix                          | :ambulance: `:ambulance:`                     |
| Deployment                            | :rocket: `:rocket:`                           |
| MacOS fix                             | :apple: `:apple:`                             |
| Linux fix                             | :penguin: `:penguin:`                         |
| Windows fix                           | :checkered_flag: `:checkered_flag:`           |
| In progress                           | :construction: `:construction:`              |
| Adding CI system                      | :construction_worker: `:construction_worker:` |
| Analysis or tracking code             | :chart_with_upwards_trend: `:chart_with_upwards_trend:` |
| Removing a dependency                 | :heavy_minus_sign: `:heavy_minus_sign:`       |
| Adding a dependency                   | :heavy_plus_sign: `:heavy_plus_sign:`         |
| Docker                                | :whale: `:whale:`                             |
| Configuration files                   | :wrench: `:wrench:`                           |
| JS package.json                       | :package: `:package:`                         |
| Merging branches                      | :twisted_rightwards_arrows: `:twisted_rightwards_arrows:` |
| Poor code/needs improvement           | :hankey: `:hankey:`                           |
| Reverting changes                     | :rewind: `:rewind:`                           |
| Breaking changes                      | :boom: `:boom:`                               |
| Post-review changes                   | :ok_hand: `:ok_hand:`                         |
| Accessibility                         | :wheelchair: `:wheelchair:`                   |
| Moving/renaming repository            | :truck: `:truck:`                             |
| Others                                | [Get Creative](http://www.emoji-cheat-sheet.com/)  |

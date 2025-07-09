Here you'll find all the Git and Github standards used for this project.

Contents:
- [Template PR](https://github.com/EnzoGrn/Vermines/wiki/Normes#template-pr)
- [Norme commits](https://github.com/EnzoGrn/Vermines/wiki/Normes#norme-commits)
- [Norme branches](https://github.com/EnzoGrn/Vermines/wiki/Normes#norme-branches)
- [Semantic versioning](https://github.com/EnzoGrn/Vermines/wiki/Normes#semver-rules)
- [Issue](https://github.com/EnzoGrn/Vermines/wiki/Normes#issue)

# Template PR

## Verification method

- Check that tests have been performed.
- Check documentation.
- Reject if not done.

## Template for PR

For the PR title, put the issue or Notion ticket, then the scope separated with a hyphen, and add a description. Example: `Notion #22 - Workflows: build & test`

```markdown
## Pull Request

### Description
Please provide a brief summary of the changes and the purpose of this pull request.

### Related Issue(s)
Please list any related issue(s) or feature request(s) that are addressed by this pull request. Use the following format: "Fixes #IssueNumber".

### Changes Made
Please describe the changes made in this pull request. Include relevant details such as new features, bug fixes, or improvements.

### Testing
Outline the testing steps taken to verify the changes made in this pull request. Include information on any automated tests or manual testing performed.

### Screenshots (if applicable)
If your changes include visual modifications or new UI elements, please provide screenshots or GIFs demonstrating the changes.

### Checklist
- [ ] I have tested these changes thoroughly.
- [ ] The code follows the project's style guide and coding conventions.
- [ ] I have updated the relevant documentation (if applicable).
- [ ] All tests passed successfully.
- [ ] I have checked for any potential conflicts with other branches.

### Additional Notes (if any)
Add any additional notes, concerns, or information that may be helpful for reviewers.

### Reviewer(s) (optional)
If you have any specific individuals in mind to review this pull request, you can mention them here.

### Definition of Done
Specify the criteria that need to be met for this pull request to be considered complete and ready for merging.
```

# Norme commits

Norme KARMA: http://karma-runner.github.io/6.4/dev/git-commit-msg.html

## **Format of the commit message:**

```markdown
<type>(<scope>): <subject>
<BLANK LINE>
<body>
<BLANK LINE>
<footer>
```

## **Example commit message:**

```markdown
fix(middleware): ensure Range headers adhere more closely to RFC 2616

Add one new dependency, use `range-parser` (Express dependency) to compute
range. It is more well-tested in the wild.

Fixes #2310
```

## Message subject (first line)

The first line cannot be longer than 72 characters and should be 
followed by a blank line. The type and scope should always be lowercase 
as shown below.

### Allowed `<type>` values:

- **feat** for a new feature for the user, not a new feature for build script. Such commit will trigger a release bumping a MINOR version.
- **fix** for a bug fix for the user, not a fix to a build script. Such commit will trigger a release bumping a PATCH version.
- **perf** for performance improvements. Such commit will trigger a release bumping a PATCH version.
- **docs** for changes to the documentation.
- **style** for formatting changes, missing semicolons, etc.
- **refactor** for refactoring production code, e.g. renaming a variable.
- **test** for adding missing tests, refactoring tests; no production code change.
- **build** for updating build configuration, development tools or other changes irrelevant to the user.
- **chore** for any change that doesn't impact production (light baking, assets, etc).

### Example `<scope>` values:

- init
- runner
- watcher
- config
- web-server
- proxy
- etc.

The `<scope>` can be empty (e.g. if the change is a global or difficult
to assign to a single component), in which case the parentheses are
omitted. In smaller projects such as Karma plugins, the `<scope>` is empty.

## Message body

Just as in the `<subject>`, use the imperative, 
present tense: "change" not "changed" nor "changes". Message body should
 include motivation for the change and contrasts with previous behavior.

## Message footer

### Referencing issues

Closed issues should be listed on a separate line in the footer prefixed with "Closes" keyword like this:

```bash
Closes #234

```

or in the case of multiple issues:

```bash
Closes #123, #245, #992

```

### Breaking changes

All breaking changes have to be mentioned in footer with the
description of the change, justification and migration notes.

```bash
BREAKING CHANGE:

`port-runner` command line option has changed to `runner-port`, so that it is
consistent with the configuration file syntax.

To migrate your project, change all the commands, where you use `--port-runner`
to `--runner-port`.

```

Any commit with the breaking change section will trigger a MAJOR 
release and appear on the changelog independently of the commit type.

# Norme branches

![Git-branching-model_page-0001 jpg](https://github.com/user-attachments/assets/44d9fdb0-e8bc-4060-bd5c-cd05ff165a1b)

**Code Flow Branches**

These branches which we expect to be permanently available on the 
repository follow the flow of code changes starting from development 
until the production.

- **Development** (*dev*)
    
    All new features and bug fixes should be brought to the development branch. Resolving developer codes conflicts should be done as early as here.
    
- **QA/Test** (*test*)
    
    Contains all codes ready for QA testing.
    
- **Master** (*master*)
    
    The production branch, if the repository is published, this is the default branch being presented.
    

Except for Hotfixes, we want our codes to follow a one-way merge starting from dev > test > master.

## **Temporary Branches**

As the name implies, these are disposable branches that can be created and deleted by need of the developer or deployer. There are several types:

- **Feature**
- **Bugfix**
- **Hotfix**
- **Experimental**
- **Build**
- **Release**
- **Merge**
- **Docs**

### **#1 - Feature Branch**

Feature branches are used when developing a new feature or enhancement which has the potential of a development lifespan longer than a single deployment. When starting development, the deployment in which this feature will be released may not be known. No matter when the feature branch will be finished, it will always be merged back into the dev branch.

- Must branch from: `dev`
- Must merge back into: `dev`
- Branch naming convention: `feature`

### **#2 - Bug Fix Branch**

Bug branches differ from feature branches only semantically. Bug branches will be created when there is a bug on the live site that should be fixed and merged into the next deployment. For that reason, a bug branch typically will not last longer than one deployment cycle. Additionally, bug branches are used to explicitly track the difference between bug development and feature development. No matter when the bug branch will be finished, it will always be merged back into `dev`.

- Must branch from: `dev`
- Must merge back into: `dev`
- Branch naming convention: `bugfix`

### **#3 - Hot Fix**

A hotfix branch comes from the need to act immediately upon an undesired state of a live production version. Additionally, because of the urgency, a hotfix is not required to be be pushed during a scheduled deployment. Due to these requirements, a hotfix branch is always branched from `master` branch. This is done for two reasons:

- Development on the `dev` branch can continue while the hotfix is being addressed.
- A `master` branch still represents what is in production. At the point in time where a hotfix is needed, there could have been multiple commits to `dev` which would then no longer represent production.
- Must branch from: `master`
- Must merge back into: `dev` and `master`
- Branch naming convention: `hotfix`

### **#4 - Experimental**

Any new feature or idea that is not part of a release or a sprint. A branch for playing around.

- Must branch from: `dev`
- Must merge back into: `dev`
- Branch naming convention: `test`

### **#5 - Build**

A branch specifically for creating specific build artifacts or for doing code coverage runs.

- Must branch from: `dev`
- Must merge back into: `dev`
- Branch naming convention: `build`

### **#6 - Release**

A branch for tagging a specific release version.

- Must branch from: `dev`
- Must merge back into: `dev`
- Branch naming convention: `release`

### **#7 - Merging**

A temporary branch for resolving merge conflicts, usually between the latest development and a feature or Hotfix branch. This can also be used if two branches of a feature being worked on by multiple developers need to be merged, verified and finalized.

- Must branch from: `branch` where the merge conflicts are.
- Must merge back into: `dev`
- Branch naming convention: `merge`

### #8 - Docs

A docs branch is used for updating documentation, such as README files, user guides, or API documentation. This type of branch is dedicated to changes that don't affect the codebase directly but are crucial for maintaining clear and up-to-date documentation.

- Must branch from: `dev` or `master`, depending on the documentation's nature
- Must merge back into: `dev` and `master`
- Branch naming convention: `docs`

## How to write the branch name ?

So you need to use a **category** (seen below), and add to it:

- A reference
- A description

### **Reference**

After the category, there should be a "`/`" followed by the reference of the issue/ticket you are working on. If there's no reference, just add `no-ref`.

### Description

After the reference, there should be another "`/`" followed by a description which sums up the purpose of this specific branch. This description should be short and "kebab-cased".

By default, you can use the title of the issue/ticket you are working on. Just replace any special character by "`-`".

**To sum up, follow this pattern when branching:**

```
git branch <category/reference/description-in-kebab-case>
```

**Examples:**

- You need to add, refactor or remove a feature:
`git branch feature/issue-42/create-new-button-component`
- You need to fix a bug:
`git branch bugfix/issue-342/button-overlap-form-on-mobile`
- You need to fix a bug really fast (possibly with a temporary solution):
`git branch hotfix/no-ref/registration-form-not-working`
- You need to experiment outside of an issue/ticket:
`git branch test/no-ref/refactor-components-with-atomic-design`

If you want to use a notion ticket instead of issue, write “`notion-xxx`” for reference.

# SemVer Rules

## The SemVer Format

SemVer’s format is simple yet profound, with three numeric identifiers:

> `Major.Minor.Patch`
> 
- **Major Version (X):** Increments with incompatible API changes or major shifts, signaling a break from backward compatibility.
- **Minor Version (Y):** Increments with new, backward-compatible features, indicating enhancement without breaking previous functionalities.
- **Patch Version (Z):** Increments with backward-compatible bug fixes that address incorrect behavior without altering functionality.

## Pre-release and Build Metadata

SemVer also includes provisions for pre-release and build metadata:

- **Pre-release versions** are denoted by appending identifiers such as `-alpha`, `-beta`, or `-rc` to the version number.

 `-alpha` and `-beta` are **prerelease** labels, but they indicate different stages of development maturity. Here's the key difference between the two:

**1. `alpha` (Alpha Stage)**

- **Early Development**: An **alpha** version is typically the first release of a feature or project. It is meant for testing, but the software is usually incomplete and may have a significant number of bugs or missing features.
- **Experimental**: This stage is used to experiment with new ideas, and changes are expected as feedback is gathered.
- **Audience**: It's usually intended for **internal testing** or for developers who want to test early, unstable features.
- **Example**: `1.0.0-alpha.1` (first alpha version of `1.0.0`).

**2. `beta` (Beta Stage)**

- **Feature Complete**: A **beta** version indicates that most or all features are implemented. However, there may still be some known issues, and the focus is now on fixing bugs rather than adding features.
- **Testing and Stabilization**: This stage is used to identify and fix bugs, and ensure that the product is stable and performs well.
- **Audience**: It's typically released to a **wider audience** than the alpha stage, often to early adopters or users who can provide valuable feedback before the final release.
- **Example**: `1.0.0-beta.1` (first beta version of `1.0.0`).

`-rc` suffix stands for "Release Candidate." It is a type of **prerelease** version that indicates the software is almost ready for final release but may still have minor issues or bugs to resolve.

In SemVer, a version might look like this: `1.0.0-rc.1` .

- **Build metadata** can be appended using a plus sign and series of dot-separated identifiers, providing additional versioning information.

## Here’s how SemVer fits into this Git Flow model:

1. **Feature Branches:** Align with minor version or patch updates. They are created from the
develop branch and merged back after completion, often resulting in a
minor version bump or a patch.
2. **Release Branches:** Created from develop when it’s time for a release. The version number
is assigned based on the changes adhering to SemVer rules. After the
release, they are merged into main and back into develop.
3. **Hotfix Branches:** For urgent fixes, hotfix branches are created from main. These
typically increment the patch version and, once fixed, are merged back
into main and develop, followed by an immediate release.

## Examples

### Application in Software Types - Games

Games frequently undergo significant evolution, demanding clear communication through versioning.

- **Major Releases (e.g., From “The Witcher 3” to “The Witcher 4”):** Signify complete overhauls, new game mechanics, or sequels.
- **Minor Releases (e.g., New map in “Among Us”):** Introduce new features such as maps, modes, or substantial content that don’t redefine the entire game.
- **Patches (e.g., Bug fixes in “Cyberpunk 2077”):** Address performance improvements, bug fixes, or minor tweaks.

# Issue

This norme is for issue from bugs, not mandatory for others.

Title example `Minimap – The yellow frame moves outside the minimap when zoomed out`

The title is structured to be clear, specific, and informative at a glance. Here’s a breakdown of its composition:
1. Component/Context (What part of the system is affected?)

👉 "Minimap"

    This immediately tells the reader that the issue is related to the minimap system.
    If someone is skimming a list of issues, they can quickly identify which area of the project this concerns.

2. Problem Description (What is happening?)

👉 "The yellow frame moves outside the minimap"

    "The yellow frame" → Specifies what element is affected.
    "Moves outside the minimap" → Describes the issue in a way that is immediately understandable.

3. Condition/Trigger (When does it happen?)

👉 "when zoomed out"

    Provides the condition under which the bug occurs.
    This helps developers quickly reproduce and understand when the issue manifests.

```
## 📝 Description  
<!-- Describe the issue or requested feature concisely.  
If it's a bug, explain clearly what is not working.  
If it's a feature request, describe what you would like to see implemented. -->  

## 📸 Screenshots (if applicable)  
<!-- Add screenshots to illustrate the issue or requested feature.  
If it's a bug, an image showing the error can help understand the issue more quickly.  
Use annotations if necessary. You can use Paint. -->  

## 📌 Steps to reproduce the problem (if bug)  
<!-- Provide detailed steps to reproduce the issue.  
Be as precise as possible so that anyone can replicate it without ambiguity. -->  
1. **Step 1**: …  
2. **Step 2**: …  
3. **Step 3**: …  

## ✅ Expected behaviour  
<!-- Describe what should normally happen.  
This helps differentiate the expected outcome from the actual issue. -->  

## ❌ Observed behaviour  
<!-- Describe what is actually happening.  
Mention how it differs from the expected behaviour and, if possible, specify under what conditions it occurs. -->  

## 💡 Possible solution (optional)  
<!-- If you have an idea for a fix, suggest it here.  
This could be a potential cause of the issue or a technical suggestion for resolving it. -->  

## 📋 Additional information  
- **Project version:** `vX.Y.Z` <!-- Replace with the exact project version concerned. -->  
- **Platform:** `Windows / macOS / Linux` <!-- Specify the operating system used. -->  
- **Unity version:** `XXXX.X.XXfX` <!-- Indicate the exact Unity version used. -->  
```
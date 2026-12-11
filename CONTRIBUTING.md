# Full Stack SAP Contributing Guide

Thanks for wanting to help. Every fixed tcode and every new lesson makes the path a bit easier for the next person who starts from zero. Whether this is your first contribution or your tenth, read this guide before you start. It saves you and the reviewers time.

_Note:_ a pull request for an issue that is already assigned to someone else **will be closed without review**.

## Table of Contents
* [Curriculum Structure](#curriculum-structure)
* [Label Meanings](#label-meanings)
* [Ground Rules](#ground-rules)
* [How to Contribute](#how-to-contribute)
   * [Types of Changes](#types-of-changes)
   * [Repo Specific Contribution Guides](#repo-specific-contribution-guides)
   * [Check Before Doing Anything](#check-before-doing-anything)
   * [Being Assigned an Issue](#being-assigned-an-issue)
   * [Creating an Issue](#creating-an-issue)
   * [Setting Up Your Local Clone](#setting-up-your-local-clone)
   * [Working on an Issue](#working-on-an-issue)
   * [Opening a Pull Request](#opening-a-pull-request)
* [Using AI Tools](#using-ai-tools)
* [Further Help](#further-help)

## Curriculum Structure

These terms come up in issues, reviews and on the site. Use them the same way so everyone knows what you mean.

* **Path**: The broadest level. Each path covers one area of SAP development, and they are numbered in the order we recommend: `00` SAP Basics, `01` ABAP basics, `02` ABAP Cloud: RAP and CDS, `03` CAP, `04` Fiori and UI5, `05` Integration Suite, `06` SAP Business AI. Electives (PI/PO, BTP administration) sit outside the numbering.
* **Lesson**: One idea, 5 to 15 minutes. Every lesson has the same 8 sections: Goal, Prerequisites, The idea, Hands-on, Tcodes and tools, Common mistakes, Check yourself, Next lesson.
* **Status**: A lesson is either `upcoming` (written or planned, hands-on not yet verified) or `live` (every hands-on step has been run on a free system on its `lastVerified` date).
* **HomeCrew**: The fictional company every lesson uses for its examples (a regional trade services business: cleaning, plumbing, air-con). Never use a real company.

## Label Meanings

These are the labels used across our repos. An issue can have more than one.

* **lesson**: Involves the content of a lesson
* **mistake**: Something in a lesson is wrong or out of date (a tcode, menu path, name or link)
* **new lesson**: A lesson being written, or claimed by someone who wants to write it
* **trial status**: A free SAP system or trial went offline, came back or changed its limits
* **bug**: Something on the website isn't working as intended
* **good first issue**: Good for first-time contributors

## Ground Rules

These keep the curriculum trustworthy. A pull request that breaks one won't be merged.

1. **Never invent SAP facts.** If you aren't sure a tcode, limit, menu path or product name is current, write `TODO(verify): <what to check>` and list it in the pull request.
2. **Free systems only.** Every hands-on step must run on a free tool or trial. No paid courses, and no S-user-only SAP Notes as the only source.
3. **Nothing from real projects.** No client names, and no code, screenshots or documents from your employer or a customer.
4. **No SAP software or copyrighted material.** Don't link or upload unofficial copies of SAP software, trial images, leaked docs or paid course content.
5. **Only images you have the right to share.** Your own screenshots of a trial system are fine.

## How to Contribute

### Types of Changes

| Change | Where to start |
| --- | --- |
| A wrong tcode, menu path, name or link in a lesson | Edit the file on GitHub, or open a **Lesson mistake** issue |
| A free SAP trial went offline, came back or changed | Open a **Free SAP system changed** issue |
| A new lesson, or a lesson marked "Upcoming" | Open a **Write or claim a lesson** issue before you start writing |
| A bug, accessibility problem or layout issue on the site | Open a **Site bug** issue |
| A new feature or a bigger change | Start a [Discussion](https://github.com/fullstacksap/fullstacksap/discussions) first, so nobody builds something that won't be merged |

### Repo Specific Contribution Guides

Each repo can have its own guide with the details for that repo (setup, file layout, checks). Read it as well as this one.

| Repo | Guide |
| --- | --- |
| [fullstacksap](https://github.com/fullstacksap/fullstacksap) (website and lessons) | [CONTRIBUTING.md](https://github.com/fullstacksap/fullstacksap/blob/main/CONTRIBUTING.md) |

### Check Before Doing Anything

Search the repo's [open issues](https://github.com/fullstacksap/fullstacksap/issues) and [pull requests](https://github.com/fullstacksap/fullstacksap/pulls) first. If someone already reported the same thing, add what you know to that issue instead of opening a new one.

### Being Assigned an Issue

Comment on the issue that you'd like to work on it, with a short note on how you'd approach it. Wait until a maintainer assigns it to you before you start. If an assigned issue goes quiet for three weeks, it is freed up for someone else.

Small fixes to a lesson (a typo, a wrong tcode, a broken link) don't need an issue or an assignment. Open the pull request directly.

### Creating an Issue

Use the issue templates. They ask for the details a reviewer needs, such as the lesson URL, what's wrong and how you know. Questions that aren't bugs go to [Discussions](https://github.com/fullstacksap/fullstacksap/discussions).

### Setting Up Your Local Clone

You only need a local clone for bigger changes. For a one-line lesson fix, click the pencil icon on the file in GitHub and it forks the repo for you.

1. Fork the repo with the **Fork** button.
2. Clone your fork:
   ```bash
   git clone https://github.com/<your-username>/fullstacksap.git
   cd fullstacksap
   ```
3. Add the original repo as `upstream`, so you can pull in new changes:
   ```bash
   git remote add upstream https://github.com/fullstacksap/fullstacksap.git
   ```
4. Follow the repo's own guide to install and run it.

### Working on an Issue

1. Update your `main` first:
   ```bash
   git checkout main
   git pull upstream main
   ```
2. Create a branch named after what it does, for example `lesson/sap-basics-02-system-landscape`, `fix/lesson-01-tcode` or `feat/path-map`:
   ```bash
   git checkout -b fix/lesson-01-tcode
   ```
3. Make your change. Keep it to one change per branch.
4. Commit with a message that says what changed, then push to your fork:
   ```bash
   git push origin fix/lesson-01-tcode
   ```

### Opening a Pull Request

1. Open a pull request from your branch to `main` in the original repo.
2. Fill in the pull request template. Link the issue with `Closes #123`.
3. Say **how you know** each SAP fact is right: a link to SAP Help, a screenshot from a trial, the release you checked.
4. A maintainer reviews it. Expect questions about sources. That's the job, not distrust.

Never push to `main` directly. Maintainers merge.

## Using AI Tools

AI assistants are welcome. You're responsible for what you submit:

* Run every hands-on step yourself. A lesson that was only generated, never run, will be sent back.
* Check every SAP fact against a source. Models confidently invent tcodes and menu paths.
* Say in the pull request which parts an AI wrote.

## Further Help

* Questions about SAP, a lesson or the project: [Discussions](https://github.com/fullstacksap/fullstacksap/discussions)
* Everyone here follows our [Code of Conduct](CODE_OF_CONDUCT.md).
* Security problems: see [SECURITY.md](SECURITY.md). Please don't open a public issue.

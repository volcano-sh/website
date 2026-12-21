
---
title: "Contribution"
sidebar_position: 1
---

# Welcome

Welcome to Volcano!

- [Before You Start](#before-you-start)
  - [Code of Conduct](#code-of-conduct)
  - [Community discussions](#community-discussions)
  - [Community Expectations](#community-expectations)
- [Getting Started](#getting-started)
- [Your First Contribution](#your-first-contribution)
  - [Find Something to Work On](#find-something-to-work-on)
    - [Find a Good Topic](#find-a-good-topic)
    - [Work on an Issue](#work-on-an-issue)
    - [File an Issue](#file-an-issue)
- [Contribution Workflow](#contribution-workflow)
  - [Open a Pull Request](#open-a-pull-request)
- [Code Review](#code-review)
- [Commit Message Format](#commit-message-format)
- [Testing](#testing)

## Before You Start

### Code of Conduct

All Volcano contributors must read and observe the [Code of Conduct](https://github.com/volcano-sh/website/blob/master/CODE_OF_CONDUCT.md).

### Community discussions

To better communicate with developers in the Volcano community, please subscribe to the Volcano channel by following these steps:

- Join the CNCF `volcano` channel on [Slack](https://cloud-native.slack.com/archives/C011GJDQS0N) to participate in community discussions.

### Community Expectations

Volcano is an open-source project driven by the Volcano community, which strives to promote a healthy, friendly, and productive environment.

The community is committed to developing a system that helps run high-performance workloads, such as AI, ML, and deep learning applications, on Kubernetes. Building such a system would be impossible without the support of community contributors with similar aspirations.

- For details about the community roles, see [Community Membership](../Contribution/communitymembership). If you make significant contributions, you may become eligible for a more advanced role in the community.

## Getting Started

- For more information on building and deployment, see [setup](../GettingStarted/Installation).

## Your First Contribution

You can contribute in different areas, including filing issues, developing features, fixing critical bugs, and getting your work reviewed and merged.

If you have any questions about the development process, visit the [Slack Channel](https://cloud-native.slack.com/archives/C011GJDQS0N) ([sign up](https://join.slack.com/t/volcano-sh/shared_invite/enQtNTU5NTU3NDU0MTc4LTgzZTQ2MzViNTFmNDg1ZGUyMzcwNjgxZGQ1ZDdhOGE3Mzg1Y2NkZjk1MDJlZTZhZWU5MDg2MWJhMzI3Mjg3ZTk)) or join our [mailing list](https://groups.google.com/forum/#!forum/volcano-sh).

### Find Something to Work On

You are welcome to open issues concerning documentation, report bugs, and submit changes to the repositories.

Feel free to optimize code that does not follow best coding practices, perform code refactoring, or write and run test cases.

The following steps will help you get started.

#### Find a Good Topic

There are [multiple repositories](https://github.com/volcano-sh/) within the Volcano organization, each containing beginner-friendly issues that do not require deep knowledge of the Volcano project.

For example, in [Volcano Issues](https://github.com/volcano-sh/volcano/issues), you can choose issues labeled with [help wanted](https://github.com/volcano-sh/volcano/issues?q=is%3Aopen+is%3Aissue+label%3A%22help+wanted%22) or [good first issue](https://github.com/volcano-sh/volcano/issues?q=is%3Aopen+is%3Aissue+label%3A%22good+first+issue%22).

New contributors are welcome to work on these issues.

Another good way to get started is to find a document that needs improvement, for example, a document that is missing a link or contains a broken link. For details on the workflow, see [Contribution Workflow](#contribution-workflow).

#### Work on an Issue

When you are ready to work on an issue, reply with `/assign` or `/assign @yourself` on the issue.

The bot will then assign the issue to you, and your GitHub username will appear in the `Assignees` section.

#### File an Issue

You are welcome to file issues in Volcano sub-repositories.

*Example:* You can file an issue for [Volcano](https://github.com/volcano-sh/volcano/issues).

Follow the submission guidelines when you open an issue.

## Contribution Workflow

All contributors are welcome to open issues and create pull requests.

The contribution workflow is as follows:

- Create a topic branch from the repository's default branch (currently `master` for this repository).
- Edit and commit your changes.
- Make sure the [commit message format](#commit-message-format) is followed.
- Push changes in the topic branch to your personal fork of the repository.
- Submit a pull request (PR) to [Volcano](https://github.com/volcano-sh/volcano). The PR must receive approval from at least two community maintainers before it can be merged.

### Open a Pull Request

Volcano follows the standard [GitHub pull request](https://help.github.com/articles/about-pull-requests/) process.

Volcano bot will apply structured labels to your PRs.

It also provides suggestions on commands in your PRs to facilitate review.

These `/command` options can be annotated to trigger auto-labeling and notifications. For more information, see [command reference documentation](https://go.k8s.io/bot-commands).

### Code Review

To make it easier for your PRs to receive reviews:

- Follow [good coding guidelines](https://github.com/golang/go/wiki/CodeReviewComments).
- Write [good commit messages](https://chris.beams.io/posts/git-commit/).
- Break down large changes into smaller, logically independent chunks that are easy to understand.
- Label your PRs properly so that they can be sent to appropriate reviewers. The bot will help you through the entire PR submission process.

### Commit Message Format

In the subject line, mention the changes you have made, and in the message body, explain why these changes were made.

```shell
scripts: add test code for metamanager

Unit test code is added to improve code coverage for metamanager.

Fixes #12
```

A more formal format is as follows:

```shell
<subsystem>: <what changed>

<why this change was made>

<footer>
```

The first line is the subject, which can contain up to 70 characters. The second line is normally a blank line. The third line can contain up to 80 characters and explain why the change was made. Ensure that the other lines do not contain more than 80 characters so that the message can be easily read on GitHub as well as using various Git tools.

Note: If your pull request does not receive enough attention, you can reach out to the reviewers on Slack.

### Testing

After a PR is opened, the Volcano bot automatically performs multiple types of testing on it. The location of the test code and the environment requirements vary depending on the type of test.

- Unit testing: Used to check whether a specific function works properly. Unit test source code is in the same package as its corresponding source code. You can easily run unit tests locally.
- Integration testing: Used to check interactions between package components or between Volcano components and Kubernetes control plane components, such as the API server.
- End-to-end (E2E) testing: Used to test system consistency. See [Volcano E2E tests](https://github.com/volcano-sh/volcano/tree/master/test/e2e).

Each PR has to pass all test cases before it can be reviewed.

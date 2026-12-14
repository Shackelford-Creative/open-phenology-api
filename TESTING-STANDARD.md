# Shackelford Creative testing standard

This is the Testing section of the Shackelford Creative Code Standard v1.1. It is copied here because the Standard's home repository is private. Change it only when the owner approves a revision of the Standard, and update every copy at the same time.

These rules apply to every repository in the `Shackelford-Creative` organization. Where a repository's own standard sets a lower bar, this section wins. A stronger project requirement still applies.

The goal is robust testing limited to what is essential, because the projects are large. Each test and each CI run must protect against a named risk.

## Coverage

Every pull request covers 100% of the lines and branches it adds or changes. This includes application and library code, scripts and tooling, UI components and stories. Existing untested code does not have to be brought up to 100% until a pull request changes it.

Web page content does not need tests: page text, static HTML and CSS. Scripts that run on a page still need 100% coverage. The repository's existing page-rule checks keep running.

## Unit tests first

Use unit tests. Add a functional test (browser, integration, end-to-end or packed-install) only when a unit test cannot reach the behavior, such as a real DOM, a cross-package install, accessibility or CSP checks, or a platform API. The pull request states why the functional test is needed.

## Essential runs only

CI runs only the checks that protect against a named risk. Each repository's list of CI runs is approved by the owner. A run is added or removed only with the owner's approval.

## Where tests run

Web and other non-native projects run CI on GitHub-hosted runners only.

Native apps run CI on GitHub-hosted runners: macOS runners for Apple apps, using simulators for iOS, iPadOS and watchOS, and Windows runners for Windows apps. A project tests on physical devices only where runners and simulators have proven unreliable for that project. The repository records each such case with its evidence. Bit Rink's real-watch test is one: the watch simulator is 64-bit and cannot show 32-bit crashes. To request a device run, the agent asks the owner in the session, stating what to test and why, and records the request and the result on the issue or pull request.

## OS versions

A native app's testing is not done until it passes on each OS version below. A version means a major release, such as iOS 26 or macOS 26.

- **Mobile apps** (phone, tablet and watch): the newest two major versions of each OS the app runs on, on simulators or real devices.
- **Mac apps:** the newest two major versions of macOS, on GitHub-hosted runners, virtual machines or real Macs. macOS has no simulator.
- **Windows apps:** Windows 11, on any virtual machine that runs Windows 11 or on a real PC. GitHub's Windows runners run Windows Server, so they do not meet this rule on their own.

## Bugs

Every bug found before a release is fixed in that release, whether or not it is related to the work in progress. The release waits until every bug is fixed.

Every bug fix follows these steps:

1. Fable designs the fix and posts the design as a comment on the bug's GitHub issue.
2. Opus builds the fix in a pull request linked to the issue.
3. Fable reviews the pull request as a GitHub pull request review.
4. If Fable requests changes, Opus revises and Fable reviews again. Fable redesigns only if the design was wrong. After three rejected rounds, the agent stops and reports to the owner.

Fable's approving review and green CI are enough to merge a fix only where the repository's rules already let an agent merge. Production merges, Standard and agent-instruction changes, and other owner-approved merges still need the owner.

## Shared diagnostics

Use synthetic providers and credentials for shared diagnostic tests. When changing shared diagnostics, verify privacy, unknown values, preservation of the original failure, recovery reporting, and snapshot integrity where applicable. Changes to durable incident contracts also require the applicable storage and acknowledgment checks.

## Format

`{issue title} #{issue number}`

Each pull request title should include the `issue title` followed by the `issue number`.

*Tip: When you view an individual GitHub issue, it displays the issue title followed by the issue number at the top of the page, so it can simply be copied and pasted as the pull request title.*

## Examples

Given an issue number `123` and issue title `style(receipt): improve vertical rhythm`, the relevant pull request should be named:

`style(receipt): improve vertical rhythm #123`

## DO

1. Begin each pull request title with the relevant issue's title.
2. End each pull request title with the issue number.
3. Use the [imperative mood](https://chris.beams.io/posts/git-commit/#imperative).
4. Wrap any code, such as `Class_Name`, `method()`, `$property`, `$variable`, or `@tag`, in backticks.
5. Add `Closes #{issue number}` if the pull request should close the issue upon merging.
6. Follow the pull request template within reason. Before submitting, remove all HTML comments and any headings that do not apply. This will result in cleaner presentation of issue when it is consumed via an API by third-party apps like Slack.

## DO NOT

1. Do not end pull request titles with a period.
2. Do not exceed 72 characters in pull request title.

## Roles & Capabilities

- **Support/Marketing/Community**
    - Submit PR
- **Development**
    - Submit PR
    - Code review
- **Senior Development**
    - Submit PR
    - Code review
    - Merge PR
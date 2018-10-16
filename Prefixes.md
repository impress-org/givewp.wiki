## What is a Prefix?

A prefix indicates the type of change associated with an issue, commit, or pull request.

## Prefix Format

`<type>: <issue title|commit message>`

Each issue, commit message, and pull request should include a prefix that communicates the type of change. The lowercase prefix begins with `type` followed by a colon and a space.

## Prefix Types

The type of change within the prefix is always required. For consistency, the available types to choose from are limited to the following:

- `chore` - a task related to maintenance (builds, releases, etc.); no production code change
- `doc` - a change to inline or standalone documentation
- `feat` - a new feature; functionality that did not exist before
- `fix` - a bug fix; an improvement to existing functionality that did not meet expectations
- `format` - a change strictly limited to code formatting
- `refactor` - a refactoring of production code
- `test` - a new, improved, or refactored test; no production code change

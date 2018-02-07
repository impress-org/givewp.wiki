## Format

`{type}({scope}):`

Each issue, commit message, and pull request should include a prefix that communicates `type` and `scope`. The prefix begins with `type` in lowercase followed by `scope` wrapped in parentheses and ends with a colon.

- `type` - Required. Describes the nature of the change associated with an issue, commit, or pull request.
- `scope` - Recommended. Specifies the location of the change within the project. Format in kebab-case if `scope` requires multiple words (lowercase words separated by a `-`).

## Examples

- `build(webpack):` - Signals that the build system is affected, specifically in regards to webpack.
- `doc(donors-query):` - Signals that inline documentation within the `Donors_Query` class is affected.
- `feat(reports):` - Signals that a new reports feature is being proposed or added. 
- `style(payments-query):` - Signals that code style (e.g. whitespace) within the `Payments_Query` class is affected. 
- `fix:` - Signals that a bug exists but the `scope` of the problem is unknown. Note the unknown `scope` has been omitted.

## Benefits

The use of consistent prefixes that define `type` and `scope` of change will benefit the team in the following contexts:

- **Issues** - Prefixing issues immediately signals the type of change being proposed and which part of the project it affects.
- **Commits** - Prefixing commits logically groups together changes and makes the commit history easier to scan and understand, especially during code reviews and debug sessions.
- **Pull Requests** - Prefixing pull requests again signals the type of change being merged and which part of the project it affects.

The idea is that when a developer encounters a prefix such as `build(webpack)` or `doc(donors-query)`, they will know exactly what type of change to expect without having to dig into the details.

## Defining `type` 

The `type` of change within the prefix is always required. For consistency, the available types to choose from are limited to the following:

- `build` - A change that affects the build system or external dependencies (e.g. webpack, npm)
- `doc` - A documentation change
- `feat` - A new feature
- `fix` - A bug fix
- `font` - A font file that is added or removed
- `image` - An image file that is added or removed (e.g. JPG, GIF, PNG, SVG)
- `perf` - A code change that improves performance
- `refactor` - A code change that neither fixes a bug nor adds a feature
- `style` - A change that does not affect the meaning of code (e.g. white-space)
- `test` - A missing test or correction to an existing test

## Defining `scope` 

The `scope` of change within the prefix is optional but encouraged. `scope` can be anything specifying the location of the change. Use the guidelines below to determine `scope`.

1. **PHP Changes** - Slugify the name of the subpackage to which your change applies.
    - If the package is `Give/Emails`, then the scope is `emails`.
    - If the package is `Plugin/Some_Package`, then the scope is `some-package`.
2. **CSS/JS Changes** - Slugify the CSS or JS module. Omit any project prefixes such as `give`.
    - If the CSS module is `give-blank-slate`, then the scope is `blank-slate`.
    - If the JS module contains a class named `GiveDonor`, then the scope is `donor`.
3. **File-specific Changes** - When none of the above are relevant, slugify the filename.
    - If the filename is `admin-widgets.js`, then the scope is `admin-widgets`.
4. **Broad Scope Changes** - Finally, if the changes in question don't fit neatly into a single scope, don't stress about it. Just leave the `scope` out of the prefix.

Remember the goal is to group similar commits together and make them easier to scan in a commit log, on GitHub, or within Slack. So the actual name of the `scope` isn't as important as the consistency with which we use it over time.
## Format

`{type}({scope}):`

Each issue, commit message, and pull request should include a prefix that communicates `type` and `scope` of change. The lowercase prefix begins with `type` followed by `scope` wrapped in parentheses and ends with a colon.

- `type` - Required. Describes the nature of the change associated with an issue, commit, or pull request.
- `scope` - Recommended. Specifies the location of the change within the project. Format in kebab-case if `scope` requires multiple words (lowercase words separated by a `-`).

## Examples

- `build(webpack):` - Signals that the build system is affected, specifically in regards to webpack.
- `doc(donors-query):` - Signals that inline documentation within the `Donors_Query` class is affected.
- `feat(reports):` - Signals that a new reports feature is being proposed or added. 
- `style(payments-query):` - Signals that code style (e.g. whitespace) within the `Payments_Query` class is affected. 
- `fix:` - Signals that a bug exists but the `scope` of the problem is unknown. Note the unknown `scope` has been omitted.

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

The `scope` of change within the prefix is optional but encouraged. For consistency, the available scopes to choose from are limited to the following:

### Admin Scopes

- `admin-welcome` - Admin Welcome screen
- `admin-form` - Admin Form screens
- `admin-donation` - Admin Donation screens
- `admin-donor` - Admin Donor screens
- `admin-report` - Admin Report screens
- `admin-setting` - Admin Settings screens
- `admin-email` - Admin email templates or settings
- `admin-license` - Admin license settings
- `admin-add-on` - Admin Add-ons screen
- `admin-tool` - Admin Tools screens
- `admin-shortcode` - Admin shortcode builder
- `admin-widget` - Admin widget screen
- `admin-tinymce` - Admin TinyMCE editor
- `admin-notice` - Admin notices
- `admin-gateway` - Admin gateway configuration

### Front End Scopes

- `form` - Front-end form functionality or presentation
- `shortcode` - Front-end shortcode
- `widget` - Front-end widget
- `notice` - Front-end notices
- `login` - Front-end user login
- `gateway` - Front-end payment processing (on form submission)

### Updates

- `update` - A change related to plugin update
- `db-update` - A change related to database update 

### Configuration

- `webpack`
- `gulp`
- `bower`
- `eslint`
- `travis`
- `phpunit`

### Miscellaneous

- `api` - Give API
- `cli` - Give CLI
- `cron` - WP Cron
- `compat` - Compatibility with other plugins/themes
- `language` - A change related to translations
- `font` - Added, removed, or updated font

### Vendor 

- `accounting`
- `chosen`
- `float-labels`
- `magnific`
- `repeater`
- `tooltip`
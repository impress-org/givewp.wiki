## Format

`<type>(<scope>):`

Each issue, commit message, and pull request should include a prefix that communicates `type` and `scope` of change. The lowercase prefix begins with `type` followed by `scope` wrapped in parentheses and ends with a colon.

- `type` - Required. Describes the nature of the change associated with an issue, commit, or pull request.
- `scope` - Recommended. Specifies the location of the change within the project. Format in kebab-case if `scope` requires multiple words (lowercase words separated by a `-`).

## Examples

- `build(webpack):` - Signals that the build system is affected, specifically in regards to webpack.
- `doc(donor):` - Signals that inline documentation related to donor functinoality class is affected.
- `feat(admin-report):` - Signals that a new report feature in WP Admin is being proposed or added. 
- `style(donation):` - Signals that code style (e.g. whitespace) related to donation functionality is affected. 
- `fix:` - Signals that a bug exists but the `scope` of the problem is unknown. Note the unknown `scope` has been omitted.

## Defining `type` 

The `type` of change within the prefix is always required. For consistency, the available types to choose from are limited to the following:

- `build` - A change that affects the build system or external dependencies (e.g. webpack, npm)
- `dep` - A deprecated piece of code
- `design` - A visual change to the user interface
- `doc` - A documentation change within the source code
- `epic` - An epic comprised of multiple issues
- `feat` - A new feature
- `fix` - A bug fix
- `font` - A font file that is added or removed
- `image` - An image file that is added or removed (e.g. JPG, GIF, PNG, SVG)
- `perf` - A code change that improves performance
- `qa` - An issue involving manual testing for quality assurance
- `refactor` - A code change that neither fixes a bug nor adds a feature
- `style` - A change that does not affect the meaning of code (e.g. white-space)
- `test` - A missing test or correction to an existing test
- `web-doc` - A change to website documentation

## Defining `scope` 

The `scope` of change within the prefix is optional but encouraged. For consistency, choose from the following whenever possible:

### Admin

These scopes pertain to issues within WP Admin.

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
- `admin-plugins` - Admin Plugins screen where plugins are installed/activated/updated

### Front End

These scopes pertain to issues on the front end of the website.

- `form` - Front-end form functionality or presentation
- `donor` - Front-end donor
- `donation` - Front-end donation
- `shortcode` - Front-end shortcode
- `widget` - Front-end widget
- `notice` - Front-end notices
- `login` - Front-end user login
- `gateway` - Front-end payment processing (on form submission)

### Updates

These scopes pertain to plugin or database updates.

- `update` - A change related to plugin update
- `db-update` - A change related to database update 

### Configuration

These scopes pertain to configuration files found in the plugin's root directory.

- `composer`
- `webpack`
- `npm`
- `gulp`
- `bower`
- `eslint`
- `travis`
- `phpunit`
- `phpcs`
- `git`
- `github`

### Miscellaneous

These scopes pertain to a variety of issues that don't fit neatly into other categories.

- `i18n` - Internationalization
- `a11y` - Accessibility
- `api` - Give API
- `cli` - Give CLI
- `cron` - WP Cron
- `compat` - Compatibility with plugins, themes, or server environments
- `gdpr` - General Data Protection Regulation
- `gutenberg` - Functionality specific to Gutenberg
- `jest` - UI testing
- `sessions` - PHP Sessions
- `wiki` - GitHub Wiki

### Vendor

These scopes pertain to third-party vendor scripts or styles that are used by the plugin.

- `accounting`
- `chosen`
- `float-labels`
- `magnific`
- `repeater`
- `tcpdf`
- `tooltip`

### Other Give Repositories

Give add-ons and other supporting repositories should only use a single scope based on the repository slug. Every issue within that repository should use that scope. This makes it easier to differentiate non-core issues when viewed alongside all other issues.

- `2checkout` - 2Checkout
- `americloud` - Americloud Payments
- `authorize` - Authorize Gateway
- `aweber` - Aweber
- `braintree` - Braintree Gateway
- `ccavenue` - CCAvenue
- `constant` - Constant Contact
- `convertkit` - Convertkit
- `csv-toolbox` - CSV Toolbox
- `currency` - Currency Switcher
- `display-donors` - Display Donors
- `dwolla` - Dwolla
- `edd-sl` - EDD Software Licensing API Extended
- `email-reports` - Email Reports
- `fee-recovery` - Fee Recovery
- `countdown` - Form Countdown
- `ffm` - Form Field Manager
- `gift-aid` - Gift Aid
- `gocardless` - GoCardless
- `analytics` - Google Analytics
- `iats` - iATS
- `juspay` - Juspay
- `mailchimp` - MailChimp
- `manual` - Manual Donations
- `mollie` - Mollie
- `payfast` - PayFast
- `paymill` - Paymill
- `paypal-pro` - PayPal Pro
- `paytm` - Paytm
- `payumoney` - PayUmoney
- `pdf-receipts` - PDF Receipts
- `per-form-gateways` - Per Form Gateways
- `quickbooks` - Quickbooks Payments
- `razorpay` - Razorpay
- `recurring` - Recurring Donations
- `settings-api-eg` - Settings API Example
- `snippet` - Snippet Library
- `sofort` - Sofort
- `square` - Square
- `stripe` - Stripe
- `tributes` - Tributes
- `website` - Website
- `woocommerce` - WooCommerce
- `zapier` - Zapier
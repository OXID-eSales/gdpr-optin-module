# Change Log for OXID eSales GDPR Opt-In Module

All notable changes to this project will be documented in this file.
The format is based on [Keep a Changelog](http://keepachangelog.com/)
and this project adheres to [Semantic Versioning](http://semver.org/).

## [v4.6.0] - unreleased

### Added
- Support for PHP 8.6

### Changed
- Update module to work with OXID eShop 7.7
- Updated `phpunit/phpunit` from `^12.5` to `^13.4` (dev dependency)

### Removed
- Support for PHP 8.3

## [v4.5.0] - 2026-10-08

### Changed
- Update module to work with OXID eShop 7.6
- Upgrade the test suite to PHPUnit 12.5

### Fixed
- Add file extension to exported files

## [v4.4.0] - 2026-04-08

### Changed
- Updated to work with OXID eShop 7.5.x
- Minimum PHP version is now 8.3, tested up to PHP 8.5

## [v4.3.0] - 2025-10-13

# Changed
- Update test setup to run with shop 7.4.x

## [v4.2.0] - 2025-04-10

### Added
- PHP 8.4 support

### Fixed
- Make checkbox `oegdproptin_userregistration` required in user registration page [#0006863](https://bugs.oxid-esales.com/view.php?id=6863)
- Add missing styling for 'Export User Data' button

## [v4.1.0] - 2024-10-14

### Added
- User Data Export Feature**: Administrators can now export a user's personal data as a ZIP file, encompassing all available information related to that user. 

### Removed
- Support of PHP 8.1

## [v4.0.0] - 2023-03-15

### Added
- Shop 7.1 dependencies match
- PHP 8.2 support
- Interfaces for currently existing services

### Changed
- Use ModuleSettings service directly instead of providing proxy methods for every setting in ViewConfig

### Removed
- Smarty support
- Use getService from shop instead of ServiceContainer trait in code (but still used for tests)
- Send original service to template instead of OptInTrait proxy implementation
- Automatic registration of classes as services from the "Service" directory
- PHP 8.0 support

## [v3.0.1] - 2023-05-12

### Fixed
- Use Symfony filesystem instead of deprecated Webmozart
- Change Apex to default theme for codeception-modules and codeception-page-objects in GitHub Actions

## [v3.0.0] - 2023-05-05

### Added
- Support for twig template engine
- Support for PHP version 8.0 and 8.1
- Code quality tools: phpcs, phpstan, phpmd
- Development workflows with test and code style check runners
- Module works on smarty engine (Smarty related extensions in views/smarty resp. views/admin_smarty directory)
- Module works on twig engine (Twig related extensions in views/twig resp. views/admin_twig directory)
- Added codeception tests.
- Duplicated code extracted to trait `OxidEsales\GdprOptinModule\Traits\ReviewOptin`
- Trait `OxidEsales\GdprOptinModule\Traits\ServiceContainer`
- Service `OxidEsales\GdprOptinModule\Service\ModuleSettings`
- Service `OxidEsales\GdprOptinModule\Service\Reviewoptin`

### Changed
- Adapted module to work with OXID eShop 7.0.x
- Source code moved to ``src`` folder
- Tests and quality tools configurations collected in ``tests`` folder
- Small refactoring: extracted services
- Adapted test to work with OXID eShop 7.0.x and without testing library
- File copyright headers updated
- License updated - OXID Module and Component License instead of GPL
- Readme updated to clarify shop version compatibility

### Removed
- Support for PHP 7.4


## [v2.3.4] - unreleased

### Changed
- License updated - now using OXID Module and Component License

## [v2.3.3] - 2021-04-09

### Fixed
- Fix tests for 6.3 compilation testing library

## [v2.3.2] - 2021-03-12

### Fixed
- Remove deprecated getSession method usage
- Renamed language files to be coherent with other modules naming [PR-9](https://github.com/OXID-eSales/gdpr-optin-module/pull/9)

## [v2.3.1] - 2020-07-08

### Changed
- Improved the documentation

## [v2.3.0] - 2019-10-22

### Changed
- Dropped support for PHP 7.0.

## [v2.2.2] - 2020-11-27

### Changed
- Documentation was removed from repository. Check readme file for the new documentation location.

### Fixed
- Fixed compatibility section in readme

## [v2.2.1] - 2019-10-21

### Fixed
- Add checkboxes offset class for wave theme in registration, billing and shipping forms
- Fix checkboxes highlight on click (green text) in registration form to work separately for each checkbox.
- Module version number is now correct. 

## [v2.2.0] - 2019-07-12

### Added
- Column witdth is now flexible in contact form [PR-8](https://github.com/OXID-eSales/gdpr-optin-module/pull/8)

### Changed
- Dropped support for PHP 5.6.

### Fixed
- Check if checkbox should be visible on load [PR-7](https://github.com/OXID-eSales/gdpr-optin-module/pull/7)

## [v2.1.2] - 2018-10-11

### Fixed
- Fix unclosed "<strong>" elements [PR-6](https://github.com/OXID-eSales/gdpr-optin-module/pull/6)
- Remove unnecessary "checkbox" class usage [PR-6](https://github.com/OXID-eSales/gdpr-optin-module/pull/6)

## [v2.1.1] - 2018-07-06

### Changed
- Use dropdown instead of radio buttons for contact form module settings.

## [v2.1.0] - 2018-05-07

### Added
- Added opt-in for updating invoice address.
  * New module setting blOeGdprOptinInvoiceAddress.
  * Application/views/blocks/user_checkout_billing_feedback.tpl
  * Application/views/blocks/user_invoice_address_form.tpl
  
### Changed
- The following templates have been changed
  * Application/views/blocks/user_shipping_address.tpl renamed to Application/views/blocks/user_address.tpl
  * Application/views/blocks/user_checkout_shipping_change.tpl renamed to Application/views/blocks/user_checkout_change.tpl
  * Application/views/blocks/user.tpl
  * Application/views/blocks/user_shipping_address_form.tpl
  * Application/views/blocks/user_checkout_shipping_feedback.tpl
- Documentation was updated.  

## [v2.0.0] - 2018-04-06

### Changed
- The GDPR Opt-In Module was fully ported as described in
  [modules porting guide](https://docs.oxid-esales.com/developer/en/6.0/update/eshop_from_53_to_6/modules.html).

[v4.6.0]: https://github.com/OXID-eSales/gdpr-optin-module/compare/v4.5.0...b-7.7.x
[v4.5.0]: https://github.com/OXID-eSales/gdpr-optin-module/compare/v4.4.0...v4.5.0
[v4.4.0]: https://github.com/OXID-eSales/gdpr-optin-module/compare/v4.3.0...v4.4.0
[v4.3.0]: https://github.com/OXID-eSales/gdpr-optin-module/compare/v4.2.0...v4.3.0
[v4.2.0]: https://github.com/OXID-eSales/gdpr-optin-module/compare/v4.1.0...v4.2.0
[v4.1.0]: https://github.com/OXID-eSales/gdpr-optin-module/compare/v4.0.0...v4.1.0
[v4.0.0]: https://github.com/OXID-eSales/gdpr-optin-module/compare/v3.0.1...v4.0.0
[v3.0.1]: https://github.com/OXID-eSales/gdpr-optin-module/compare/v3.0.0...v3.0.1
[v3.0.0]: https://github.com/OXID-eSales/gdpr-optin-module/compare/v2.3.3...v3.0.0
[v2.3.4]: https://github.com/OXID-eSales/gdpr-optin-module/compare/v2.3.3...b-6.x
[v2.3.3]: https://github.com/OXID-eSales/gdpr-optin-module/compare/v2.3.2...v2.3.3
[v2.3.2]: https://github.com/OXID-eSales/gdpr-optin-module/compare/v2.3.1...v2.3.2
[v2.3.1]: https://github.com/OXID-eSales/gdpr-optin-module/compare/v2.3.0...v2.3.1
[v2.3.0]: https://github.com/OXID-eSales/gdpr-optin-module/compare/v2.2.1...v2.3.0
[v2.2.2]: https://github.com/OXID-eSales/gdpr-optin-module/compare/v2.2.1...v2.2.2
[v2.2.1]: https://github.com/OXID-eSales/gdpr-optin-module/compare/v2.2.0...v2.2.1
[v2.2.0]: https://github.com/OXID-eSales/gdpr-optin-module/compare/v2.1.2...v2.2.0
[v2.1.2]: https://github.com/OXID-eSales/gdpr-optin-module/compare/v2.1.1...v2.1.2
[v2.1.1]: https://github.com/OXID-eSales/gdpr-optin-module/compare/v2.1.0...v2.1.1
[v2.1.0]: https://github.com/OXID-eSales/gdpr-optin-module/compare/v2.0.0...v2.1.0
[v2.0.0]: https://github.com/OXID-eSales/gdpr-optin-module/compare/v1.0.0...v2.0.0

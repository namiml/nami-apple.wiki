# v3.0.0-rc.03 (Sep 28, 2022)

# Changelog

## New Features

- Added new Smart Text variables: `pricePerMonth`, `durationInMonths`, `durationInMonthsSungular`, `periodInMonths`, `periodNumberInMonths`, `percentagePriceDifferenceFromSku`. See [Paywall Smart Text](https://docs.namiml.com/v2.0/docs/paywall-smart-text) for details.
- Added `NamiCustomerManager.registerAccountStateHandler` to make it easier to respond to login and logout calls. See [SDK Reference](https://docs.namiml.com/v2.0/reference/registeraccountstatehandler) for details.
- Support for paywalls with more than one group of products

## Bugfixes

- Fix logging when incorrect App Platform ID is used

## Enhancements

- Improved support for new Paywall templates: Penguin, Pacific, Trident, Starfish & Mantis. See [Paywall Templates](https://docs.namiml.com/v2.0/docs/understanding-the-paywall-creator-layout) for details.
- Improved log messages related to campaign launch.

## Maintenance

- Internal improvements to the CI/CD pipeline


# v3.0.0-rc.02 (Jul 05, 2022)

# Changelog

## New Features

- Improved support for paywall templates

## Bugfixes

- Refresh call in NamiEntitlementManager fixed

# v3.0.0-rc.01 (Jun 27, 2022)

# Changelog

## New Features

- Support for more paywall templates.
- Improved image caching for template paywalls.

# v3.0.0-alpha.05 (Jun 21, 2022)

# Changelog

## New Features

- Ability to optionally specify Vendor ID or Advertiser ID for advanced use cases
- Added call to manually trigger refresh of entitlement state from Nami servers
- Removed out of band entitlement setting in favor of server to server API

## Bugfixes

- Internal fixes around handling of transactions
- Handles larger data sets from Nami
- Improved logging
- Bug fixes and stability updates

# v3.0.0-alpha.04 (Jun 08, 2022)

# Changelog

## New Features

- Improvements that simplify campaign launch
- SDK interface refinements for usability
- Improvements when used by SwiftUI apps
- Bug fixes and stability updates

# v3.0.0-alpha.02

# Changelog

## New Features

- Paywall template layout refinement
- Improved paywall presentation on iPad
- SDK interface updates for usability

# v3.0.0-alpha.01 (May 17, 2022)

# Changelog

## New Features

- Support for paywall a/b testing campaigns.
- Support for new paywall templates.
- SDK usability improvements including easier to understand method interfaces.
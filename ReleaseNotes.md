<img align="right" width="250" height="47" src="./media/Gematik_Logo_Flag.png"/> <br/>    

# Release portal-disease

## Release 1.9.7
- Updated minor/patch versions of dependencies

## Release 1.9.6
- Updated minor/patch versions of dependencies
- Added new side navigation from portal-core (FEATURE_FLAG_CORE_SIDENAV)

## Release 1.9.5
- Removed FEATURE_FLAG_DISEASE_STATUS_ORDER_NODEFAULT
- Removed FEATURE_FLAG_FOOTER_LINKS_CORRECTION
- Updated @gematik/demis-portal-core-library to 4.4.8
- Updated minor/patch versions of dependencies
- Adapted renovate.json
- Added min-release-age to .npmrc
- Migrated from Karma/Jasmine to Vitest/Browser/Playwright for unit testing
- Removed FEATURE_FLAG_PORTAL_DISEASE_LAYOUT

## Release 1.9.4
- Removed FEATURE_FLAG_PLACEHOLDER_REMOVAL
- Updated @gematik/demis-portal-core-library to 4.4.6 incl. a11y improvements for pastebox, repeater and dialogs
- Removed FEATURE_FLAG_REFERENCE_FIELD
- Updated minor/patch versions of dependencies
- Updated NGINX-Base-Image to 1.31.6

## Release 1.9.3
- Fixed broken CSS in steps navigation

## Release 1.9.2
- Removed FEATURE_FLAG_PORTAL_HEADER_FOOTER: forms footer is now always rendered
- Added reference field in disease choice form
- Removed FEATURE_FLAG_DISEASE_AUTOCOMPLETE
- Removed FEATURE_FLAG_WITHOUT_CONTACT_POINT_USE
- Fixed broken absolute layout
- Removed placeholder texts from non-select input fields

## Release 1.9.1
- Fixed third party license collection
- Removed FEATURE_FLAG_PORTAL_ACCESSIBILITY
- Fixed broken indentation for form field groups
- Updated hexHexDummy data
- Changed disclaimer text for non-nominal notified person
- Updated NGINX-Base-Image to 1.31.2

## Release 1.9.0

- Added address-toggle field type for switchable addresses in questionnaires
- Changed order of clinical status options and removed default value for it (FEATURE_FLAG_DISEASE_STATUS_ORDER_NODEFAULT)
- Removed usage parameter from contact (FEATURE_FLAG_WITHOUT_CONTACT_POINT_USE)
- Fixed styling errors for different spacings and diversity problems
- Updated @gematik/demis-portal-core-library to 4.2.5
- Fixed a bug on clearing the disease choice, that lead to a crash of the microfrontend
- Fixed clipboard import overwriting pasted coding values with the default NASK in follow-up notifications (§ 6.1) and dynamically loaded repeat sections

## Release 1.8.0

- Removed forward button when on last page
- Updated form submission handling
- Removed @angular/platform-browser-dynamic
- Migrated components to standalone
- Removed FEATURE_FLAG_MIXED_FOLLOW_UP
- Removed FEATURE_FLAG_PORTAL_ERROR_DIALOG_FILTERING
- Updated @gematik/demis-portal-core-library to 4.2.2
- Added correctly configurable logging
- Used generic filter select from portal-core for disease choice and type of institution (FEATURE_FLAG_DISEASE_AUTOCOMPLETE)
- Updated NGINX-Base-Image to 1.31.0
- Removed FEATURE_FLAG_OUTLINE_DESIGN
- Added unit test for knowledge database link
- Removed FEATURE_FLAG_PORTAL_PAGE_STRUCTURE

## Release 1.7.0

- Added § 7.3 follow-up notification (FEATURE_FLAG_FOLLOW_UP_7_3)
- Updated NGINX-Base-Image to 1.30.0
- Removed FEATURE_FLAG_FOLLOW_UP_NOTIFICATION_PORTAL_DISEASE
- Used datepicker with default placeholder
- Updated @gematik/demis-portal-core-library to 3.2.1
- Added filtering of validation errors in the dialog after submitting a notification (FEATURE_FLAG_PORTAL_ERROR_DIALOG_FILTERING)

## Release 1.6.2

- Updated NGINX-Base-Image to 1.29.7
- Updated package name to @single-spa-community/angular
- Removed 7.3 disease anonymous notification
- Fixed a bug, where symptoms could not be selected properly for a chosen disease
- Updated @gematik/demis-portal-core-library to 3.2.0

## Release 1.6.1

- Used fixed version of formly-datepicker from portal-core 3.0.7 and removed obsolete code
- Enabled BSNR validation for questionnaire fields
- Updated @gematik/demis-portal-core-library to 3.0.8
- Dependency updates because of GHSA-g93w-mfhg-p222
- Fixed a bug where the click in the input for the choice of the disease code system did not open the code system selection dialog
- Simplified FUTS configuration

## Release 1.6.0

- Updated Angular to v21
- Updated @gematik/demis-portal-core-library to 3.0.5
- Added accessibility statement footer link (FEATURE_FLAG_PORTAL_ACCESSIBILITY)
- Removed FEATURE_FLAG_NEW_API_ENDPOINTS
- Removed CPU limit in helm chart
- Marked notification status as required
- Added handling of mixed follow-up notifications with both §6.1 and §7.1 codes (FEATURE_FLAG_FOLLOW_UP_MIXED_CODES)
- Removed istio helm chart
- Fixed change detection bug with expressions
- Changed imprint link and add ids in footer (FEATURE_FLAG_FOOTER_LINKS_CORRECTION)
- Fixed change detection bug with questionnaires

## Release 1.5.3

- hide hospitalization copy checkboxes for follow up notification
- Updated @gematik/demis-portal-core-library to 2.3.9
- Updated Angular dependencies to version 19.2.18 and 19.2.19
- Removed data-cy attributes from elements
- Adapted gender enum according to openapi model, added gender other x
- Added systemVersion parameter to formly input and gateway output FHIR codings

## Release 1.5.2

- Updated @gematik/demis-portal-core-library to 2.3.8
- Removed FEATURE_FLAG_DISEASE_DATEPICKER
- Enabled formly fields to have tooltips aside their labels
- Disabled Sandbox for ChromeHeadless browser to run karma tests in CI
- Updated Base Image to 1.29.4-alpine3.23-slim
- Fixed a issue in the hexhex logic for follow-up notifications
- Integrated form footer from core library
- Removed FEATURE_FLAG_PORTAL_PASTEBOX
- Added routing and header for § 7.3 anonymous notification (FEATURE_FLAG_ANONYMOUS_NOTIFICATION)
- Added loading-spinner

## Release 1.5.1

- Removed FEATURE_FLAG_PORTAL_ERROR_DIALOG
- Updated @gematik/demis-portal-core-library to 2.3.6
- Updated Angular dependencies to version 19.2.17
- Improved clipboard logic for follow-up notification
- Refined follow-up pop-up dialog text
- Fixed hospitalization checkbox sync in questionnaires with current address change

## Release 1.5.0

- Fixed form and pdf issues with §6.1 follow-up notifications
- Disease-Notification now entails versions of code systems
- Implemented notifiedPersonNotByName config from Portal-Core
- Updated @gematik/demis-portal-core-library to 2.3.3
- Fixed pdf naming issue for 7.3 notification

## Release 1.4.3

- Added FEATURE_FLAG_DISEASE_STRICT for strict §6.1 coming with FHIR profile 7.x
- Removed FEATURE_FLAG_PORTAL_SUBMIT and FEATURE_FLAG_PORTAL_ERROR_DIALOG_ON_SUBMIT
- Switch to SectionHeader from Portal-Core (FEATURE_FLAG_PORTAL_PAGE_STRUCTURE)
- add code field to quantities
- Update ngx-formly to 7.0.0
- Update @gematik/demis-portal-core-library to 2.3.2
- Fixed a bug were the information about the pregnancy week was not sent to the backend
- Update NGINX-Base-Image to 1.29.3
- Implement §6.1 follow-up notification (FEATURE_FLAG_FOLLOW_UP_NOTIFICATION_PORTAL_DISEASE)

## Release 1.4.2

- Removed FEATURE_FLAG_PORTAL_REPEAT
- Add quantity validation for number type input fields
- add configmap checksum as annotation to force pod restart on configmap change
- Updated openapi-generator-cli to 2.23.3
- Update @angular-devkit/build-angular to 19.2.17
- Fix change detection issue for 7.3 notification
- Update @gematik/demis-portal-core-library to 2.2.3

## Release 1.4.1

- Fix background block for submit dialog
- Upgraded dependencies
- Added test:coverage npm script to run a single test run with coverage report
- Enable quantities for nested questionnaires
- Used generic datepicker for all date fields (FEATURE_FLAG_DISEASE_DATEPICKER)
- Remove feature flag FEATURE_FLAG_HOSP_COPY_CHECKBOXES
- Use submit- and spinner-dialog from Portal-Core (FEATURE_FLAG_PORTAL_SUBMIT)

## Release 1.4.0

- Switch to errorDialog from CoreLibrary for submit (FEATURE_FLAG_PORTAL_ERROR_DIALOG_ON_SUBMIT)
- add new API endpoints activated by feature flag FEATURE_FLAG_NEW_API_ENDPOINTS
- add fhir-profile header for futs requests

## Release 1.3.7

- Upgraded to Angular 19

## Release 1.3.6

- Added hotfix for submit dialog

## Release 1.3.5

- Implementation of §7.3 notification (non nominal)

## Release 1.3.4

- Updated Readme license disclaimer
- Move paste box to core lib
- Update design of input fields

## Release 1.3.3

- changed inputs to outline style

## Release 1.3.2

- Updated ospo-resources for adding additional notes and disclaimer

## Release 1.3.1

- Add new font and background color

## Release 1.3.0

- First official GitHub-Release
# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

<!--
Allowed headings:
- "Added" for new features.
- "Changed" for changes in existing functionality.
- "Deprecated" for soon-to-be removed features.
- "Removed" for now removed features.
- "Fixed" for any bug fixes.
- "Security" in case of vulnerabilities.
-->
## [Unreleased]

## [0.2.2] - 2026-12-24Z

### Changed

* Dark Mode Bug Fixes HMA-13013, HMA-13020

## [0.2.1] - 2026-12-09Z

### Changed

* Dark Mode Bug Fixes HMA-12922,HMA-13033, HMA-13027

## [0.2.0] - 2026-11-23Z

### Changed

* Dark Mode Changes HMA-12074

## [0.1.19] - 2026-08-21Z

### Changed

* Updated tax calculator £ and % textviews- HMA-11966, HMA-11991

## [0.1.18] - 2026-08-13Z

### Changed

* Updated Java, AGP, Kotlin & 3rd Party Library versions

## [0.1.17] - 2026-07-28Z

### Changed

* Updated SDK version from 34 to 36

## [0.1.16] - 2026-07-23Z

### Changed

* Added SecondaryButtonWithUnderLine
* Updated builds settings

## [0.1.15] - 2026-07-06Z

### Changed

* Increased select row view icon size to improve accessibility
* Updated corner radius in menu panel row view for long press

## [0.1.14] - 2026-06-11Z

### Changed

* Updated compose component MenuPanelRow with the white background and rounded corners- HMA-11677

## [0.1.13] - 2026-05-06Z

### Changed

* Updated the notification icon in the Menu item panel- HMA-11620

## [0.1.12] - 2026-02-13Z

### Changed

* Updated compose component MenuPanelRow to support external webpage navigation with icon- HMA-112673

## [0.1.11] - 2026-01-23Z

### Changed

* Java version is upgraded from 11 to 17
* Android gradle plugin version upgraded from 7.4.1 to 8.5.1
* Updated kolin version to 1.9.22
* Added new compose component MenuPanelRow - HMA-11141

## [0.1.10] - 2025-09-17Z

### Changed

* Fix for TextView Compose Component for Accessibility talk back issue - HMA-9778

### Changed

## [0.1.9] - 2025-09-16Z

* Fix for TextView Compose Component for Accessibility talk back issue - HMA-9778

### Changed

## [0.1.8] - 2025-01-21Z

### Changed

* Updated the component with dark mode navigation icon for `SummaryRowView`

## [0.1.7] - 2025-01-10Z

### Changed

* Updated the component with link text style for `SummaryRowView`

## [0.1.6] - 2024-11-18Z

### Added

feature/HMA-5091-Android-Jetpack-Compose-Components-SummaryRowView
* `SummaryRowView` added in Organism.
* `PasswordInputView` component added with show/hide feature
* `requiresSequenceSpacing` parameter added to `TextInputView` to enable additional character spacing for use during sequences

## [0.1.5] - 2024-10-25Z

### Changed

* Updated the parameter order for `PrimaryCardView`

## [0.1.4] - 2024-09-30Z

### Fixed

* Fixed Modifier usage on all `HmrcButton` types

## [0.1.3] - 2024-08-28Z

### Fixed

* `TextInputView` now works again without a filter set, and you can delete the full input using backspace.

### Changed

* `BulletedTextView` content description suppressed for black circle

## [0.1.2] - 2024-08-27Z

### Changed

* `SelectRowView` aligned to top of radio button rather than centered
* Dependency updates
* The `initialInputValue` parameter of `TextInputView` and `CurrencyInputView` has been renamed to `value`

### Added

* `TextInputView` and `CurrencyInputView` now support `maxChars`

### Fixed

* `TextInputView` and `CurrencyInputView` input can now be cleared by setting the `value` parameter

## [0.1.1] - 2024-08-08Z

### Fixed

* TabBarView unselected content dark mode colors

### Changed

* New parameter `contentHorizontalPadding` on BottomSheetView
* `DonutChartView` return type modified
* `SeparatedViewContainer` views parameter changed to list

## [0.1.0] - 2024-07-26Z

### Added

* `Text` text styles for all common text usages.

## [0.0.7] - 2024-07-10Z

### Added

* `InformationMessageCardView` component.
* `DonutChartView` component.
* `Link` text style
* `SeparatedViewContainer` has a new parameter `dividerHorizontalPadding` to enable padding to be set on the divider

### Changed

* Better dark mode support for `TextInputView` and `CurrencyInputView`

## [0.0.6] - 2024-04-25Z

### Changed

* Changed how SelectRowGroup works. It now takes a list of `SelectRowViewItem` to populate the rows, and requires a
  selected item rather than relying on position.

## [0.0.4] - 2024-04-12Z

### Changed

* kotlinCompilerExtensionVersion = "1.4.2" -> "1.4.8"
* kotlin_version = "1.8.10" -> "1.8.22"
* androidx.lifecycle:lifecycle-viewmodel-compose:2.6.1 -> 2.6.2
* androidx.lifecycle:lifecycle-runtime-compose:2.6.1 -> 2.6.2
* androidx.compose.runtime:runtime-livedata:1.4.3 -> 1.5.4
* androidx.core:core-ktx:1.10.1 -> 1.12.0
* androidx.lifecycle:lifecycle-runtime-ktx:2.6.1 -> 2.6.2
* androidx.activity:activity-compose:1.7.2 -> 1.8.2
* androidx.compose.material3:material3:1.1.1 -> 1.1.2
* androidx.navigation:navigation-fragment-ktx:2.6.0 -> 2.7.6
* androidx.navigation:navigation-ui:2.6.0 -> 2.7.6
* androidx.compose:compose-bom:2022.12.00 -> 2023.10.01
* com.google.android.material:material:1.8.0 -> 1.11.0
* androidx.compose.material:material:1.4.1 -> 1.5.4
* androidx.activity:activity-compose:1.7.2 -> 1.8.2
* androidx.core:core-ktx:1.10.1 -> 1.12.0
* lifecycleVersion updated to 2.6.2
* androidx.compose.runtime:runtime-livedata:1.4.2 -> 1.5.4

## [0.0.3] - 2024-01-02Z

Initial alpha release of the HMRC Android Component Library, containing an initial subsection of HMRC Components built with Jetpack Compose!

### Added

* Initial setup of `components-compose` module
* Add `HmrcTheme` with HMRC color palette and support for dark mode colors

* Initial setup of `sample-compose` module
* Add Compose Navigation Component and set up nav graph
* Wire in BottomNavigation and AppBar
* Add sample strings from existing component library

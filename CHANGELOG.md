# Changelog

All notable changes to *Boxful for WooCommerce* are documented here. Each entry corresponds to a published [Release](../../releases).

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.1] - Unreleased

### Added
- Retry flow for pending orders: orders that didn't reach Boxful are flagged and can be re-sent, individually or in bulk.
- Self-updating: the plugin now checks this repository for new releases and updates through WordPress's native update flow.

### Changed
- Clearer order status in the Boxful panel (sent / rejected / failed).

## [1.0.0]

### Added
- Initial release: WooCommerce order sync, fulfillment integration and live shipping rates with Boxful.

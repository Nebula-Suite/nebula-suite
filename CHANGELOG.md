# Changelog

All notable changes to this package are documented here. The format is based on Keep a Changelog, and this project adheres to Semantic Versioning.

## [Unreleased]

## 1.2.0

* Removes `nebula/sample` from the suite. A live shop must not seed demo data on `setup:upgrade`. The sample moves to `nebula/tryout`.
* Adds `nebula/module-seo` ^1.0 (canonical, robots, hreflang, JSON-LD, Open Graph and sitemap) to the Free suite.

## 1.0.0

First release of the Nebula Free metapackage. `composer require nebula/suite` installs:

* `nebula/admin` ^1.4, the Nebula admin theme and its modules
* `nebula/module-admin-skins` ^1.0, extra admin skins
* `nebula/magento2-storefront-stack` ^1.0, the Nebula Storefront (theme, core, checkout, layout strip)
* `nebula/magento2-cookie-consent` ^1.0, the basic cookie consent
* `nebula/sample` ^1.0, the sample shop with theme and content

The package holds no code. It never requires a Pro package; `nebula/pro` is only suggested.

# Nebula Suite

The Free Nebula packages in one install. This is a Composer metapackage: it holds no code, only requirements.

## Install

From your Magento root:

```bash
composer require nebula/suite
bin/magento setup:upgrade
bin/magento cache:clean
```

## What it installs

| Package | What it is |
|---|---|
| `nebula/admin` (^1.4) | The Nebula admin theme and its modules |
| `nebula/module-admin-skins` | Extra admin skins |
| `nebula/magento2-storefront-stack` | The Nebula Storefront (formerly NFT) theme, core, checkout and layout strip |
| `nebula/magento2-cookie-consent` | The basic cookie consent |
| `nebula/module-seo` | Search engine basics: canonical, robots, hreflang, JSON-LD, Open Graph and sitemap |

The suite seeds no demo data, so it is safe for a live shop. To try Nebula with a sample catalogue on a throwaway shop, install `nebula/tryout` instead.

## Pro

`nebula/suite` never requires a Pro package. To add Pro, install `nebula/pro` next to it.

## Licence

Free and open source under the dual [OSL 3.0](https://opensource.org/license/osl-3-0) and [AFL 3.0](https://opensource.org/license/afl-3-0) licenses. See [LICENSE.md](LICENSE.md).

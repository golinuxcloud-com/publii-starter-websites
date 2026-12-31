# Publii Starter Websites

Free, ready-to-import website templates for the Publii desktop CMS, provided by GoLinuxCloud.

Download a starter website, import it into Publii, customize the content and design, and publish it using your preferred static hosting provider. No coding is required to get started.

## Template catalog

- [Signal Stack](templates/signal-stack/README.md) — an editorial blog about static sites, design, and publishing. [Direct download: v1.0.0 (.tar)](https://github.com/golinuxcloud-com/publii-starter-websites/releases/download/signal-stack-v1.0.0/signal-stack-blog-12-31-2026-11-08-58.tar)

Open a template’s README to choose a version and check the Publii build it was tested with. You can also [browse all GitHub Releases](https://github.com/golinuxcloud-com/publii-starter-websites/releases).

## Import a template as a new site

1. Use the template’s direct download link or download its named `.tar` under **Assets** on the release page. Do not use GitHub’s automatically generated **Source code** downloads or unpack the TAR.
2. Open Publii. If you already have a site, click its logo at the top of the left sidebar, then choose **Add new website**.
3. Select **Install from backup**, drop in the TAR or use **Choose file**, and click **Create website**. Use a new site name if Publii offers to replace an existing site.
4. Preview the restored site locally. Replace the sample content, images, author details, and legal text as needed, and configure your own domain and publishing settings before syncing.

See Publii’s [website backup documentation](https://getpublii.com/docs/website-backups.html) for the official restore instructions.

## Adding a template or version

Give each template its own `templates/<template-slug>/README.md` and link to it from the catalog. For each version, publish a GitHub Release tagged `<template-slug>-v<version>` (for example, `signal-stack-v1.0.0`) and attach the Publii backup TAR under **Assets**. Include `LICENSE` and any applicable third-party notices in the TAR, and keep the TAR out of Git. Add the direct download, release link, and tested Publii version to that template’s README.

## License

The [MIT License](LICENSE) covers the original template material GoLinuxCloud has rights to license, including for commercial use. Publii itself, third-party material, and third-party trademarks are not covered. See each template’s README for asset and license notices.

## Disclaimer

These templates are independent community resources provided as-is, without warranty or guaranteed technical support, maintenance or future compatibility updates. Users are responsible for reviewing, customizing and maintaining their websites. This project is not affiliated with or endorsed by Publii.

# Publii Starter Websites

Download a sample website, restore it in the [Publii desktop CMS](https://getpublii.com/), and use it to learn how a complete static site is put together. This repository distributes the backups through [GitHub Releases](https://github.com/golinuxcloud-com/publii-starter-websites/releases).

**Unofficial, unmaintained, and provided as-is for educational use.** GoLinuxCloud publishes these snapshots and does not own or maintain Publii. This is not an official Publii project, and there is no commitment to support, bug fixes, security updates, or compatibility with future Publii versions. If you use a starter, you are responsible for adapting, testing, fixing, and maintaining your copy.

## Template catalog

- [Signal Stack](templates/signal-stack/README.md) — an editorial blog about static sites, design, and publishing. [Direct download: v1.0.0 (.tar)](https://github.com/golinuxcloud-com/publii-starter-websites/releases/download/signal-stack-v1.0.0/signal-stack-blog-12-31-2026-11-08-58.tar)

Open a template’s README to choose a version and check the Publii build it was tested with. You can also [browse all GitHub Releases](https://github.com/golinuxcloud-com/publii-starter-websites/releases). New snapshots may be published occasionally; there is no release schedule or commitment to future updates.

## Import a template as a new site

1. Use the template’s direct download link or download its named `.tar` under **Assets** on the release page. Do not use GitHub’s automatically generated **Source code** downloads or unpack the TAR.
2. Open Publii. If you already have a site, click its logo at the top of the left sidebar, then choose **Add new website**.
3. Select **Install from backup**, drop in the TAR or use **Choose file**, and click **Create website**. Use a new site name if Publii offers to replace an existing site.
4. Preview the restored site locally. Replace the sample content, images, author details, and legal text as needed, and configure your own domain and publishing settings before syncing.

See Publii’s [website backup documentation](https://getpublii.com/docs/website-backups.html) for the official restore instructions.

## Adding a template or version

Give each template its own `templates/<template-slug>/README.md` and link to it from the catalog. For each version, publish a GitHub Release tagged `<template-slug>-v<version>` (for example, `signal-stack-v1.0.0`) and attach the Publii backup TAR under **Assets**. Keep the TAR out of Git. Add the direct download, release link, and tested Publii version to that template’s README.

## License

The [MIT License](LICENSE) covers original starter material provided by its contributors, including original material in the release archive. It does not grant rights to Publii itself, third-party material, or third-party trademarks. The starter is offered as-is; review the content and any applicable third-party terms before redistributing or publishing your copy.

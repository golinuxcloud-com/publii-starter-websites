# Publishing template releases

Choose a display name that describes the website type and design, such as **Modern Blog**, **Small Business**, or **Product Catalogue**. Keep demo branding separate from the template name. Use **Product Catalogue** for a design without a cart or checkout.

1. Give each template its own `templates/<template-slug>/README.md` and link to it from **Available Templates** in the root README.
2. Use `<template-slug>-v<version>` for the GitHub release tag and `<template-slug>-v<version>.tar` for the downloadable Publii backup. For example: `modern-blog-v0.1` and `modern-blog-v0.1.tar`.
3. Include `LICENSE` and applicable third-party notices in the backup. Attach the TAR to the GitHub Release under **Assets** and keep it out of Git.
4. Record the Publii version and build if the released backup was import-tested. Link the TAR and release from the template’s version list.

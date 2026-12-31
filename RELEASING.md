# Publishing template releases

Choose a display name that describes the website type and design, such as **Technical Blog**, **Business Studio**, or **Retail Store**. Say explicitly when a shop template does not process payments.

1. Give each template its own `templates/<template-slug>/README.md` and link to it from **Available Templates** in the root README.
2. Use `<template-slug>-v<version>` for the GitHub release tag and `<template-slug>-v<version>.tar` for the downloadable Publii backup. For example: `technical-blog-v0.1` and `technical-blog-v0.1.tar`.
3. Keep the same version in the backup's root `VERSION` file and in `input/themes/<template-slug>/config.json`. Keep `input/` at the archive root for Publii import. Include `LICENSE` and applicable third-party notices. Attach the TAR to the GitHub Release under **Assets** and keep it out of Git.
4. Record the Publii version and build if the released backup was import-tested. Link the TAR and release from the template’s version list.

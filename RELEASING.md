# Publishing template releases

Choose a display name that describes the website type and design, such as **Technical Blog**, **Business Studio**, or **Retail Store**. Say explicitly when a shop template does not process payments.

## Before publishing

1. Record the source, creator, redistribution permission, and required notice for bundled artwork and reused theme code. Check embedded and derived images too, including responsive variants, thumbnails, and social previews. Remove or replace anything that cannot be cleared. For Retail Store, check the source of `art/products.jpg` if it is used upstream, and trace the product images shipped in the backup; the current export does not contain a file at that path.
2. Remove real-person photos from fictional testimonials, including unused files and references. Check the sample policies, contact details, and business information as well.
3. Keep reviewed theme source under `templates/<template-slug>/theme/` in version control. Keep each public template’s README and screenshots with it, and keep TAR archives out of Git.
4. Put the same version in the backup’s top-level `VERSION` file and in `input/themes/<template-slug>/config.json`. Keep `input/` at the archive root and include both `LICENSE` and `THIRD-PARTY-NOTICES.md`. Preserve any applicable third-party license text.
5. Import each exact candidate as a fresh site on Windows with Publii 0.48.4, preview and export it, and record the actual build tested. Check responsive views, dark mode, navigation and search, and the Retail Store enquiry and external checkout links. Record only environments and behavior actually verified.

## Publishing

1. Use one GitHub Release tagged `v<version>` for a version shared by the templates. Attach each `<template-slug>-v<version>.tar` under **Assets** and list the downloads in the release notes. If a template ships an independent update, use `<template-slug>-v<version>` for its release tag. Publish v1.0.0 only after the rights and import checks pass.
2. Verify each public asset and update the catalog and template README download links. Add a live preview link once a public demo is available and checked.
3. Keep existing releases while users depend on their links. Retire obsolete releases only when their downloads can be removed without breaking a supported workflow.

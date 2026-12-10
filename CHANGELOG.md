# Changelog

All notable changes to this project are documented here.

## [Unreleased]

### Changed

- Update the dependencies, pnpm to 12.28.0, Node to 26.15.0 and `actions/checkout` to v7
- Put a hyphen before the `@param` descriptions, as the new oxlint rule asks
- Add a VS Code colour scheme to tell this project window apart
- Add the repo-check schema to its config and drop the author fields it no longer needs
- Move `@types/bun` to the dev dependencies
- Drop the redundant `#readme` from the package homepage
- Replace the Node benchmark by the Bun one in the README and keep the old Node measures in an archive section
- Drop the redundant `run_install` option from the CI
- Use the dot reporter and silence the test output
- Use the `semverAllMonthly` Renovate preset
- Add a `VERSION` file
- Color the VS Code window from the theme color: title bar, activity bar, status bar, badges and active tab

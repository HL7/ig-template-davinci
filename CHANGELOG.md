# Change log

Changes that may affect implementation guide authors. Template-internal clean-up is not listed.

## Unreleased - changes since 1.0.0 (2025-10-01)

Also see the changes in the parent template, `hl7.fhir.template` (ig-template-fhir).

### Changes that may need action

- **HRex version:** The Base Specs menu must now include an item called `HRex 1.2.0` (previously `HRex 1.1.0`).
- **Menu links:** The links used for the Da Vinci page checks (reading, project, conformance, security, downloads and change pages) must be plain file names of at most 100 characters, using only letters, digits, `.`, `-` and `_`, and not starting with `.`. Otherwise the build stops with an error.
- **Page checks:** A checked page that declares entities, or has a DOCTYPE other than `<!DOCTYPE html>`, now stops the build.
- **Multi-language output:** The Da Vinci checks now read the pages from `output/en`, and the downloads page must link to `../full-ig.zip`.

### Fixes

- Menu dropdown items are no longer required to use `href='#'`, in line with the new base template rule.
- `shownav=true` is recognized when set as an implementation guide parameter element as well as an extension.
- The burden reduction text now mentions HTI-4.

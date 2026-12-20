# Changelog

Version = tag.

## 0.0.1

Working version, only lightly tested, may change.

- No image view yet: the window is a list of your pictures and their facts (name, size). The main place shows the block `detail` where the picture view (`picture-view`, not built) will come.
- Data package: forms description `paint-pictures`, texts en/de, sample data pointing to the module picture; needs fs-starter 0.14.0 or newer. The generated files (check and Windows jobs, packaging) are current; the release caller builds the noarch RPM and the Windows x86_64 MSI and pins the tool at 7c8d7706.
- Written with the help of Claude Sonnet 5.5 (Anthropic).

## Unreleased

- The forms description opens against the real host (starter main 0.7.0, forms 0.9.0): `navigation = "list-detail"`, the list as `grid` (see CHECKLIST.md for what is still left out), interim `[[message]]` rows so the window shows words. Written with the help of Claude (Anthropic).

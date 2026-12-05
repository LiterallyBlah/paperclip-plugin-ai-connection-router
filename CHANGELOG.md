# Changelog

## 0.1.0

First standalone release of the reference AI connection router plugin.

- Round robin and `usage_aware` routing across the members the host offers.
- Account-wide and same-model hard limits; pinned tasks wait on their account.
- Per-agent cool-downs learned from `provider_quota` run failures.
- Built against `@paperclipai/plugin-sdk` `2026.1202.0`.
- Reproducible release tarball with `LICENSE` and `THIRD_PARTY_NOTICES.md`.

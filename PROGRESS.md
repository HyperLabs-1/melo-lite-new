# Melo Lite — Build Fix Progress
## Repo
New repo: HyperLabs-1/melo-lite-new (clean history, GPL-3.0 + NOTICE kept)
## Fixed
- CI workflow was uploading ALL apk splits instead of universal-only → fixed in .github/workflows/build.yml
- gradle-wrapper.jar was gitignored, never pushed → removed from .gitignore, force-added
- Signing secrets re-added: STORE_PASSWORD, KEY_ALIAS, KEY_PASSWORD
## In progress
- core/ submodule copied incomplete (missing core/service/autoEqService) → re-cloning old repo with --recurse-submodules and re-copying core/ on top
## Still to do
- Confirm build passes after submodule fix
- Set default: Liquid Glass ON, Auto-update OFF
- Wire up Firebase Analytics + Crashlytics dashboard

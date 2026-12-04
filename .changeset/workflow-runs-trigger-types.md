---
'eas-cli': patch
---

Add missing trigger types to `eas workflow:runs` and `eas workflow:view`: runs triggered by comments and other GitHub events show as `GitHub` with their git ref, and Expo, EAS Submit, App Store Connect, Sentry, and Observe runs no longer show as `Other`.

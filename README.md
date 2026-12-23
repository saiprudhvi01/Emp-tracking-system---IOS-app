# Employee Tracker for iOS

This SwiftUI/Xcode app uses Core Location and the existing Employee Tracker backend API. Open `EmployeeTracker.xcodeproj` on macOS with Xcode 15 or newer. Choose your Apple development team and use a physical iPhone to validate background tracking.

## Build a signed Ad Hoc IPA with GitHub Actions

The workflow at `.github/workflows/build-ipa.yml` is started manually from the **Actions** tab. It creates an Ad Hoc signed IPA that can be installed only on devices included in its provisioning profile.

You need an Apple Developer Program account, an Apple Distribution certificate exported as a password-protected `.p12`, and an Ad Hoc provisioning profile for bundle ID `com.company.employeetracker` that includes the target iPhone's UDID. The certificate and profile must belong to the same Apple Developer team.

Add these repository secrets under **Settings → Secrets and variables → Actions → New repository secret**:

- `APPLE_TEAM_ID`: the 10-character Apple Developer Team ID.
- `IOS_CERTIFICATE_P12_BASE64`: the certificate `.p12` file encoded as one Base64 string.
- `IOS_CERTIFICATE_PASSWORD`: the password used when exporting the `.p12` file.
- `IOS_PROVISIONING_PROFILE_BASE64`: the `.mobileprovision` file encoded as one Base64 string.

On macOS, encode a file as a single line with `base64 -i certificate.p12 | tr -d '\n'` or `base64 -i profile.mobileprovision | tr -d '\n'`. Keep the certificate, password, and profile in GitHub Secrets; do not commit them to the repository.

After adding all four secrets, open **Actions → Build iOS IPA (Signed Ad Hoc) → Run workflow**. When it succeeds, download `EmployeeTracker-signed-adhoc-ipa` from the run's **Artifacts** section.

An Ad Hoc IPA is signed but is not installed by opening the IPA file in Safari. Install it with Apple Configurator, Xcode, or an OTA installer, and ensure the iPhone UDID is included in the provisioning profile. For broader distribution, use TestFlight with an App Store Connect provisioning profile instead.

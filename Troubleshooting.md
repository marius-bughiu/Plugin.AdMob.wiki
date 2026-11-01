## Troubleshooting

This section is based on common issues seen in real projects, and on closed issues from the `Plugin.AdMob` repository.

## Choose a topic

- **iOS setup & crashes**: [Troubleshooting-iOS](Troubleshooting-iOS)
- **Android build / dependency issues**: [Troubleshooting-Android](Troubleshooting-Android)
- **Consent / UMP / GDPR**: [Troubleshooting-Consent](Troubleshooting-Consent)
- **Ads not showing (general)**: [Troubleshooting-Ads-not-showing](Troubleshooting-Ads-not-showing)
- **Banner ads**: [Troubleshooting-Banner-ads](Troubleshooting-Banner-ads)
- **Interstitial ads**: [Troubleshooting-Interstitial-ads](Troubleshooting-Interstitial-ads)
- **Native ads**: [Troubleshooting-Native-ads](Troubleshooting-Native-ads)
- **Blazor Hybrid**: [Troubleshooting-Blazor-Hybrid](Troubleshooting-Blazor-Hybrid)
- **Upgrades & target frameworks**: [Troubleshooting-Upgrades-and-target-frameworks](Troubleshooting-Upgrades-and-target-frameworks)

## Quick checklist

- **Android**: ensure `com.google.android.gms.ads.APPLICATION_ID` is set in `Platforms/Android/AndroidManifest.xml` and you have `INTERNET` + `ACCESS_NETWORK_STATE` permissions.
- **iOS**: ensure `GADApplicationIdentifier` is set in `Platforms/iOS/Info.plist` as described in [Setup](Setup). The plugin starts the SDK once consent allows ad requests.
- **Consent**: if consent is required, ads will not be requested until consent is obtained (unless you intentionally disabled consent checks).
- **New apps**: newly created / re-activated AdMob apps can take time before real ads have inventory.

# Arrow Puzzle - Privacy Policy

**Last updated:** June 24, 2026

## 1. Introduction

This Privacy Policy explains how ArrowOne ("we," "our," or "us") collects, uses, and discloses your information when you use our mobile application (the "App").

By using the App, you agree to the collection and use of information in accordance with this policy.

## 2. Information We Collect

### 2.1 Information You Provide

- **Account Information** — When you create an account, we collect your name, email address, and password. This data is sent to our backend API and stored on our servers.
- **Profile Information** — You may optionally provide an avatar URL.

### 2.2 Information Collected Automatically

- **Puzzle Progress** — Your completed levels, star ratings, and best move counts are stored locally on your device using AsyncStorage.
- **App Preferences** — Your theme selection (light/dark/system) and other preferences are stored locally.
- **Analytics Data** — We use Firebase Analytics to collect anonymized usage data, including screen views, in-app events, and crash reports. This helps us improve the App.
- **Advertising Data** — We use Google AdMob to serve advertisements. AdMob may collect your device's advertising ID (IDFA on iOS, AAID on Android) and usage data to deliver relevant ads.

### 2.3 In-App Purchases

We use RevenueCat to process in-app purchases. RevenueCat collects purchase history and entitlement information. Payment processing is handled by the App Store (Apple) or Google Play — we never receive or store your payment card details.

## 3. How We Use Your Information

- To provide and maintain the App
- To sync your progress across devices (if you create an account)
- To serve advertisements via Google AdMob
- To analyze usage patterns and improve the App via Firebase Analytics
- To process and manage in-app purchases via RevenueCat
- To send essential account-related communications

## 4. Third-Party Services

| Service | Purpose | Data Collected | Privacy Policy |
|---------|---------|---------------|----------------|
| Firebase Analytics | Usage analytics and crash reporting | Device info, events, screen views | [Firebase Privacy](https://firebase.google.com/support/privacy) |
| Google AdMob | In-app advertising | Advertising ID, device info, IP | [Google Privacy](https://policies.google.com/privacy) |
| RevenueCat | In-app purchase management | Purchase history, entitlement status | [RevenueCat Privacy](https://www.revenuecat.com/privacy) |
| Backend API (self-hosted) | User accounts and data sync | Name, email, hashed password | Contact us for details |

## 5. Data Storage and Security

- **Local Storage** — Puzzle progress, preferences, and auth tokens are stored locally using AsyncStorage (general data) and expo-secure-store (sensitive credentials). Secure Store uses the device's hardware-backed encryption (Keychain on iOS, EncryptedSharedPreferences on Android).
- **Server Storage** — Account data is transmitted to and stored on our backend servers via encrypted HTTPS connections.
- **Authentication** — We use JWT-based authentication with access and refresh tokens. Sessions expire after 7 days of inactivity.

## 6. Data Retention

- **Account Data** — Retained until you delete your account. You can request account deletion by contacting us.
- **Local Data** — Remains on your device until you clear app data or uninstall the App.
- **Analytics Data** — Retained by Firebase per their data retention policies.
- **Purchase Data** — Retained by RevenueCat as required for receipts and refunds.

## 7. Your Rights

Depending on your jurisdiction, you may have the right to:

- Access the personal data we hold about you
- Request correction or deletion of your data
- Withdraw consent for analytics and advertising (see Section 8)
- Export your data in a portable format

To exercise these rights, contact us at the email address below.

## 8. Opt-Out Choices

- **Analytics** — You may opt out of Firebase Analytics by disabling analytics in your device settings or by contacting us.
- **Personalized Ads** — You can limit ad tracking in your device settings (iOS: Settings > Privacy > Tracking; Android: Settings > Google > Ads > Opt out of Ads Personalization).
- **Account Deletion** — Contact us to request deletion of your account and associated server data.

## 9. Children's Privacy

The App is not directed at children under the age of 13. We do not knowingly collect personal information from children under 13. If you believe a child has provided us with personal data, please contact us and we will delete it.

## 10. Changes to This Policy

We may update this Privacy Policy from time to time. Material changes will be notified within the App. Continued use of the App after changes constitutes acceptance of the updated policy.

## 11. Contact Us

For questions about this Privacy Policy or to exercise your data rights, contact us at:

**Email:** privacy@arrowone.app

---

**App:** ArrowOne
**Bundle ID:** com.orangeapp.arrowone

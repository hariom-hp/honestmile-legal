---
title: Privacy Policy
---

# Privacy Policy

**HonestMile – Mileage Tracker** · Last updated: December 8, 2026

This policy explains what HonestMile ("the app", operated by **Hariom Paswan**, "we", "us") does with your information. In short: there is no account and no HonestMile server. Your trips are stored on your iPhone and backed up to your own private iCloud, and we never see them.

### 1. What the app stores

To keep your mileage log, the app stores on your iPhone in private app storage:

- **Trips:** start and end times, start and end places (names and coordinates), distance, the route driven, how the distance was measured, Business/Personal choice and business purpose.
- **Settings:** country, mileage rate, distance unit, vehicle name, default business purpose, work-hours rule and reminder choice.
- **App state:** whether you finished onboarding, a count of automatic trips this month (for the free plan limit) and whether HonestMile Pro is active.
- **Detection activity:** a list of the last 200 times Automatic detection used your location (time and a short note such as "GPS on: checking if you're driving"), shown in **Settings › Tracking › Detection activity**. It holds no places or coordinates, stays on your iPhone and is not included in the iCloud backup.

All of this stays on your iPhone using iOS file protection, and trips and routes are also backed up to your own private iCloud (see section 3). We cannot see, access or recover any of it.

### 2. Location

- HonestMile uses your iPhone's location to detect drives, measure their distance and draw their route.
- **Automatic detection is off until you turn it on** (Trips tab or Settings › Tracking). While it is off, HonestMile uses location only while you record a drive with **Start Drive** ("While Using" is enough).
- When you turn Automatic detection on and allow **Always**, HonestMile uses location in the background, even when the app is closed: GPS turns on for a short check after your phone moves and stays on only while a drive is recorded. iOS shows its blue location indicator whenever GPS runs in the background, and every time is listed in **Settings › Tracking › Detection activity**. Turn Automatic detection off at any time to stop all background location use.
- With location off, you can still add trips manually or import from CSV.
- Your location is never sent to us or any third-party ad/analytics server. You can change or turn off location access at any time in iPhone **Settings › HonestMile › Location**.

### 3. Apple services

HonestMile uses Apple system frameworks and no third-party SDKs:

- **Apple Maps (MapKit / CoreLocation geocoding)** draws trip maps, suggests places while you type, converts coordinates into place names and computes driving distances. To provide those features, Apple receives the coordinates or search queries involved directly from your device. Apple's privacy policy applies: [apple.com/legal/privacy](https://www.apple.com/legal/privacy/).
- **iCloud (CloudKit private database)** keeps an automatic backup of your trips and map routes when you are signed in to iCloud. It is stored in your own private iCloud database under your Apple account. We cannot read, access or delete it, and it is not sent to any HonestMile server. It lets your trips come back if you delete the app or move to a new iPhone.
- **App Store (StoreKit 2)** handles HonestMile Pro subscriptions. Payments and entitlement checks are processed by Apple on your device; we never see your payment details or Apple ID.

### 4. Notifications

If you turn on "Notify me after each drive", HonestMile schedules local notifications on your iPhone. No push server or device push token is used. You can turn them off in the app's Settings or in iPhone **Settings › Notifications**.

### 5. What leaves your phone

Only what you explicitly choose to share or back up:

- The automatic backup in your own private iCloud (see section 3), only while you are signed in to iCloud.
- PDF, Excel or CSV reports you export, and JSON backup files you save — they go only where you send them.
- A MileIQ CSV file you import is parsed locally on your iPhone and is never uploaded.
- If you enable iOS iCloud Backup on your device, iOS may include HonestMile's local data in your encrypted iCloud backup under your own Apple account.

### 6. What we do not do

- No analytics, no advertising, no crash-reporting or tracking SDKs.
- No tracking across apps or websites (`NSPrivacyTracking = false`).
- No selling, renting or sharing of your data with anyone.

### 7. Keeping and deleting your data

- Your data stays on your iPhone and in your private iCloud backup until you delete it.
- Delete a single trip by opening it and tapping **Delete trip**.
- Delete everything with **Settings › Data › Delete all data**. This also deletes your iCloud backup and empties the Detection activity list. If iCloud can’t be reached at that moment, the backup is deleted the next time HonestMile opens with iCloud available, before anything could be restored from it.
- Uninstalling the app removes your trips from the iPhone, but the iCloud backup stays in your iCloud so you can get your trips back. To remove it, use **Delete all data** before uninstalling, or iPhone **Settings › your name › iCloud › Manage Account Storage › HonestMile**.
- Because we never receive or store your data on any server, there is nothing stored by us to delete. You can still email us with any privacy question.

### 8. Your rights

Depending on where you live (for example under the GDPR or CCPA/CPRA), you may have the right to access, export or delete your personal data. In HonestMile you can exercise these rights directly on-device: export with **Settings › Data › Export all trips (CSV)** or **Save a backup file**, and delete as described above.

### 9. Children

HonestMile is a tool for tracking work mileage. It is not directed at children under 13 (or the equivalent minimum age in your jurisdiction), and we do not knowingly collect personal information from children.

### 10. Changes to this policy

If this policy changes, we will update this page and the "Last updated" date above. Material changes will also be noted in the app's release notes.

### 11. Contact

Developer: **Hariom Paswan**  
Questions about privacy? Email **neosdevshelp@gmail.com**.

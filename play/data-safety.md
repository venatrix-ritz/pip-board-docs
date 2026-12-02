# Play Console: Data safety answers

> Developed with AI assistance, then hand-edited, reviewed and tested.

Draft for the release build of Pip-Board (`com.venatrix.ProBoard`). Paste these into Play Console > App content > Data safety. Nothing here has been entered in Play Console.

Basis: the release build has no `INTERNET` permission (`app/src/release/AndroidManifest.xml` removes the debug-only extras; `app/src/main/AndroidManifest.xml` declares none), no SDKs for analytics or ads, and Android backup is off (`allowBackup="false"`).

## Data collection and security

| Question | Answer |
|---|---|
| Does your app collect or share any of the required user data types? | **No** |
| Is all of the user data collected by your app encrypted in transit? | Not asked once the answer above is No |
| Do you provide a way for users to request that their data be deleted? | Not asked once the answer above is No |

Why No: Google counts data as "collected" only when it leaves the device. Pip-Board reads notifications, the app list and audio files and keeps them on the phone, with no network access, so nothing is collected or shared. If Play Console asks about on-device processing, say it is processed ephemerally or kept on device only.

## Privacy policy URL

`https://venatrix-ritz.github.io/pip-board-docs/privacy/`

## Related forms to match these answers

| Form | Answer |
|---|---|
| Permissions declaration: Notification Access | Core feature. Describe: rules that play tones, read aloud and pin notifications; user turns it on in system settings. |
| Permissions declaration: `SCHEDULE_EXACT_ALARM` | Hourly chime and reminder repeats the user schedules. |
| Permissions declaration: `READ_MEDIA_AUDIO` | Playing a tone file the user picks. Under review (check B6): drop it if the system picker covers the use. |
| `QUERY_ALL_PACKAGES` | Not declared. The app uses a launcher-intent `<queries>` entry instead. |
| Ads | No ads. |
| App access | The app needs Notification Access turned on; no login. |
| Target audience | 16 and over. |

## Reviewer note for the "Do not suppress alerts" policy (Mobile Unwanted Software)

Pip-Board changes how the user's own notifications sound only by rules the user writes. The optional channel control is off by default, needs a one-time pairing the user performs, and restores the original sounds when switched off.

# Neribo Vault

A private notebook for notes, goals, diary, stories and more. Native Android app (Kotlin + Jetpack Compose) that works fully offline.

## Features

- **Separate vaults:** Notes, Ideas, Goals, Diary, Writers (stories, chapters, characters), Posts, Church records, Memories, Documents and a Developer vault (projects, bugs, tasks, plans, prompts, encrypted secrets).
- **Private by design:** app-wide PIN lock with optional fingerprint or face unlock, plus separate PINs for single vaults. No ads, no analytics, no tracking.
- **Forgiving:** deleted items wait in Recently deleted for 30 days, and text saves as you type.
- **Optional cloud sync:** Supabase backend with Google sign-in (see `supabase/`).

## Tech stack

| Area | Choice |
| --- | --- |
| Language / UI | Kotlin, Jetpack Compose |
| Local data | Room database |
| Min / target SDK | 24 / 36 |
| Package | `com.westly.neribovault` |
| Build | Gradle, GitHub Actions |

## Download the APK

1. Open the **Actions** tab and select the latest green **Build Neribo Vault APK** run.
2. Scroll to **Artifacts** and download **NeriboVault-debug-apk**.
3. Unzip it and install `app-debug.apk` on your phone (allow installs from your browser or file manager if asked).

A new APK is built on every push to `main`. You can also start a build by hand: **Actions > Build Neribo Vault APK > Run workflow**.

## Build secrets (optional)

Add these under **Settings > Secrets and variables > Actions** to turn on cloud sync and Google sign-in. Without them the app still builds and works offline.

| Secret | Purpose |
| --- | --- |
| `SUPABASE_URL` | Supabase project URL |
| `SUPABASE_ANON_KEY` | Supabase anon (public) key |
| `GOOGLE_WEB_CLIENT_ID` | Web OAuth client ID for Google sign-in |

## Project layout

```
app/        Android application module
docs/       Privacy policy, Play data safety, store listing, QA checklist, release notes
scripts/    Build helper scripts
supabase/   Database schema and account deletion SQL
web/        Account deletion web page
```

## Documentation

- [Privacy policy](docs/PRIVACY_POLICY.md)
- [Play data safety](docs/PLAY_DATA_SAFETY.md)
- [Store listing](docs/STORE_LISTING.md)
- [QA checklist](docs/QA_CHECKLIST.md)
- [Release process](docs/RELEASE.md)

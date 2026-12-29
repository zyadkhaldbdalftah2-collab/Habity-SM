# Habity SM — State

## Current Stage
- **Stage 1A (Foundation)**: Accepted on real device (commit `7653c8a`).
- **Stage 1B (Tasks, Schedule, Alerts & Focus Timer + Addendum)**: Built (`84dff49`), Android 15 launch crash fixed (`46aea64`), device-tested OK.
- **Stage 2A (Stage 1B Fixes + 3 Languages + Setup Wizard)**: Built (`19b68fc`), device-tested OK.
- **Stage 2A.1 (Design Refresh + 12h/24h Format + Template Visibility)**: Built (`304df27`), device-tested OK with notes fixed in 2B.
- **Stage 2B (Blocking & Allowed Sources + 2A.1 Device Fixes)**: Complete & device-tested (`c8b5249`): blocking works.
- **Stage 3A (Prayer + Wake-up + 3 Fixes)**: Complete & device-tested (`4cc1350`).
- **Stage 3B / 4 (XP, Rewards & Reports + 2 Fixes)**: Built & unit-tested (63/63 passed); awaiting real-device test and approval.
- **Stage 4A (Backup, Delete All, App Lock, Support & Privacy)**: Built & unit-tested (76/76 passed); awaiting real-device test and approval.

## Done (Stage 4A)
- **Manual Backup (`BackupModels.kt`, `BackupManager.kt`)**: Pure-Kotlin JSON codec (`format: "habity_sm_backup"`, `version: 1`). Exports all local Room tables + settings (excluding lock hash/salt) via SAF `CreateDocument`. Imports via SAF `OpenDocument`: validates format/version/fields first (rejects corrupt files untouched), shows preview (date + counts) + confirmation, replaces all Room tables atomically inside `db.withTransaction`, applies settings, and reschedules task/prayer/wake alarms. No Room schema change (stays v6).
- **Delete All Data (`DataResetManager.kt`, `DeleteAllConfirmDialog.kt`)**: Two-step warning + type-to-confirm (`DELETE` / `حذف`). Cancels all task, prayer (incl. voice warnings), wake, and focus alarms/notifications, stops wake sound, clears all Room tables atomically, resets `AppPreferences` to defaults, returns to onboarding/wizard offer.
- **App Lock (`AppLockPolicy.kt`, `BiometricHelper.kt`, `AppLockSetupDialog.kt`, `AppLockScreen.kt`)**: Optional 4–6 digit PIN hashed with PBKDF2WithHmacSHA256 + random salt (constant-time verify, never plain) and/or API 29+ biometric. Locks on cold start and after adjustable timeout (`immediately` / `1m` / `5m` / `off`). Never blocks wake alarm challenge, task-start screen, prayer confirmation from notifications, or focus notification actions. Forgot PIN path uses the same two-step type-to-confirm (`DELETE` / `حذف`) delete-all flow with clear warning.
- **Support**: `mailto:support@habitysm.app` button in Settings. **TODO: replace `support@habitysm.app` before release.**
- **Privacy (`PrivacyScreen.kt`)**: Plain-language Fusha/English explanation (local-only data, no account, no ads/tracking/analytics SDK, each permission's purpose, and how to revoke via App Settings button).
- **Strings & Tests**: All new copy in EN (`values/`) and Fusha (`values-ar/`) only. Added `BackupCodecTest` and `AppLockPolicyTest`. `assembleDebug` + `testDebugUnitTest` passed (76/76 across 20 files).

## Stage 4A Crash Fix (`USE_BIOMETRIC`)
- Added `<uses-permission android:name="android.permission.USE_BIOMETRIC" />` to `AndroidManifest.xml`.
- Wrapped `BiometricManager.canAuthenticate()` in `try/catch (SecurityException)` returning `false` in `BiometricHelper.isBiometricAvailable`.
- Added optional Biometric permission explanation to Privacy screen (`values/strings.xml` + `values-ar/strings.xml`).

## 5 Behavior Changes
- **Future-task gating**: Added `TaskStartPolicy.hasTaskStarted`; Home current-task card + Today's schedule + Schedule items show "Starts at HH:MM" and disable opening before start time. `TaskAlertReceiver` now sets `VISIBILITY_PUBLIC`, `setBypassDnd(true)`, and calls `startActivity` alongside `setFullScreenIntent` for start-time auto-launch.
- **3 focus exits only**: Added 10s long-press Emergency Exit (+ reason + swap) inside `FocusScreen`. Only `Finished (on time)`, `Finished early`, and `Emergency exit` exist inside a running session (no Cancel/Postpone).
- **8-digit PIN recovery code**: Generated & shown once when enabling/changing PIN; stored salted-hashed only (excluded from backups). Forgot PIN offers Recovery Code reset (regenerates code and shows once) or Delete All Data (`DELETE`/`حذف`).
- **Delete task**: Schedule long-press & task editor now show confirmation dialog (this occurrence only vs whole recurring series) and cancel alarms; blocked while that task's focus session is running.
- **Settings biometric crash**: Confirmed fixed by `61c209a` (no additional code change needed).

## Done (Stage 4B — Google Classroom Read-Only + Recovery-Code Save/Copy)
- **Recovery-code export (`RecoveryCodeDialog.kt`, `RecoveryCodeFileFormatter`)**: Added **Copy** and **Save to file** (SAF `CreateDocument("text/plain")`: app name, date, 8-digit code) to both initial PIN setup and post-recovery regeneration dialogs.
- **Google Classroom read-only (`ClassroomModels.kt`, `ClassroomTokenStore.kt`, `ClassroomAuthHelper.kt`, `ClassroomApiClient.kt`, `ClassroomSyncManager.kt`)**:
  - Uses `com.google.android.gms:play-services-auth:21.3.0` `AuthorizationClient` with **only 2 read-only scopes** (`classroom.courses.readonly`, `classroom.coursework.me.readonly`). No client secret in app, no background polling service.
  - Access token encrypted with Android Keystore AES-256-GCM in separate prefs (excluded from manual backups).
  - Disconnect revokes token, deletes encrypted tokens and `classroom_items`, keeps already-approved Study tasks. Delete All Data also clears tokens and `classroom_items`.
  - Room v6 → v7 non-destructive `MIGRATION_6_7` adding `classroom_items`. Re-sync updates `PENDING` items only, never resets `DISMISSED`, never recreates deleted approved tasks.
  - UTC → local due date/time conversion; undated items show "No due date" and require picking a date before approval.
  - Single non-blocking background sync on app open when connected + manual Sync button in `SourcesScreen`.
  - Clear Fusha/English error states (`NOT_SIGNED_IN`, `ADMIN_BLOCKED`, `NO_INTERNET`, `SCOPE_DENIED`, `API_ERROR`).
- **UI**: Replaced `SOURCES_AI` placeholder with `SourcesScreen`; added Classroom connect/disconnect card in `SettingsScreen` and Classroom section in `PrivacyScreen`.

## Stage 4B Fixes (4 issues)
- **App lock external-return bypass (`ExternalActivityGuard.kt`)**: Skips lock timeout once when returning from Google consent/account picker, SAF save/open, ringtone/audio picker, or permission settings. Normal backgrounding still locks per timeout setting.
- **Recovery-code import from file (`RecoveryCodeFileFormatter.extractCodeFromText`, `AppLockScreen.kt`)**: Added SAF `OpenDocument` "Import from file" button in the recovery dialog; extracts 8-digit code or shows plain error without crashing.
- **Classroom pending filter & sort (`ClassroomPolicy.mergeForSync`, `filterAndSortPending`)**: Past-due items auto-dismiss on sync (never deleting approved tasks); pending list shows due today/later sorted ascending with undated items last.
- **Undated approve crash fix (`SourcesScreen.kt`)**: Replaced raw `android.app.DatePickerDialog(wrappedContext, ...)` (crashed due to `LocaleHelper`-wrapped `LocalContext` not being an Activity) with Compose Material3 `DatePickerDialog` + `DatePicker`. Added unit tests for undated approve path.

## Done (Stage 3B + 2 Stage 3A Fixes)
- **Fix (1) Focus timer persistence & live silent notification**: Persisted `phaseEndEpochMs` and `sessionKey` in Room (`active_focus_session`, v5 → v6). UI derives remaining time from the persisted end timestamp (never an in-memory counter), re-syncs on `ON_RESUME`, and observes Room reactively for notification actions. `FocusNotificationManager` uses a silent `IMPORTANCE_LOW` channel (no sound/vibration) with native live countdown chronometer (`setUsesChronometer` + `setChronometerCountDown`), Pause/Resume & Finish actions, and cancels on end.
- **Fix (2) Wake-challenge Arabic normalization**: `WakeAlarmPolicy.normalizeForMatch` strips Arabic diacritics/tatweel and normalizes `أ/إ/آ/ٱ → ا`, `ة → ه`, `ى → ي`, `ؤ → و`, `ئ → ي`.
- **XP & Prayer Deductions (`RewardsEngine`, `xp_ledger`)**: 1 XP/min completed focus, +10 on time, full planned minutes on early finish (no +10), 0 on emergency exit/not-done. Unique `sourceKey` prevents double awards on restore/double-tap. Pending Stage 3A missed-prayer deductions applied once (necessary = 0), total XP clamped ≥ 0 with no debt.
- **Earned Play Time (`play_time_events`)**: 1/3 completed focus minutes, 2-hour (120m) balance cap. Extension minutes deduct from balance stopping at 0 (no debt). Entertainment tasks deduct balance; shortened when balance < duration; blocked with swap suggestion when balance is 0.
- **Badges (`badge_awards`)**: 5 badges awarded once each preserving earned date (`FIRST_TASK`, `STREAK_7_DAYS`, `FINISH_SUBJECT` = 10 study sessions, `PRAYER_WEEK_ON_TIME` = 7 consecutive 5/5 prayer days, `REDUCE_POSTPONEMENTS` = full week with ≤ 2 postponements).
- **Streak**: Daily focus completion with 1 automatic grace day per Saturday–Friday week.
- **Weekly Reports (`WeeklyReportEngine`)**: Saturday 00:00 week start; completion %, focus minutes, postponements/swaps, confirmed prayers, earned/used play time, weakest time-of-day bucket.
- **UI & Languages**: Multi-color `RewardsScreen` and `ReportsScreen`; all new strings added in `values/` (EN), `values-ar/` (Fusha), and `values-ar-rEG/` (Egyptian).
- **Room v5 → v6**: Non-destructive `MIGRATION_5_6` adding focus metadata columns and `xp_ledger`, `play_time_events`, `badge_awards` tables.
- **Unit tests**: Added `RewardsEngineTest`, `WeeklyReportEngineTest`, `MIGRATION_5_6` (`MigrationTest`), Arabic normalization (`WakeAlarmPolicyTest`), and `phaseEndEpochMs` restore (`FocusSessionRestoreTest`). 63/63 passed.

## Stage 3B Device Fixes (4 issues)
- **External wake alarm audio**: Added SAF `OpenDocument` (`audio/*`) picker alongside system ringtone picker, persistable read URI permission, chosen file name display, `USAGE_ALARM` playback with automatic fallback to default alarm sound.
- **Prayer confirmation gating**: "I prayed" / "Missed?" shown only after `PrayerProtectionPolicy.hasPrayerStarted(now, prayerTime)`; future prayers show "Not yet".
- **Prayer voice warnings (TTS)**: Adjustable before-prayer warning (default 10m) and after-prayer check prompt (default 20m, skipped if already `PRAYED`, opens confirmation + "I prayed" action), respecting `OFF` / `GENTLE_SILENT`, scheduled via `AlarmManager` and rescheduled on boot/time change.
- **Accessibility status refresh**: `refreshAccessibility()` called on `Lifecycle.Event.ON_RESUME` so Focus screen updates immediately after enabling Accessibility in settings.
- **Strings & Tests**: All new strings in EN, Fusha, Egyptian; added gating and voice-mode tests in `PrayerProtectionPolicyTest` (65/65 passed).

## Wake-Alarm & Gating Fixes (3 issues)
- **Full-screen alarm & DND bypass**: Wake channel sets `setBypassDnd(true)` and `VISIBILITY_PUBLIC`; receiver attempts direct `startActivity` alongside `setFullScreenIntent`; `WakeAlarmSoundPlayer` sets `setVolume(1f, 1f)` on `USAGE_ALARM`. `PrayerScreen` shows `perm_full_screen_banner` + settings button when wake alarm is enabled without full-screen intent permission (refreshed on `ON_RESUME`).
- **Trial screen sound**: `WakeChallengeScreen` plays the selected alarm sound (including external SAF audio) via `DisposableEffect` while open and stops on dispose/dismiss/snooze.
- **Date+time prayer gating**: Added `PrayerProtectionPolicy.hasPrayerStarted(now: LocalDateTime, prayerDate, prayerTime)` used in `PrayerScreen`, with tests verifying 02:29 AM vs Fajr 05:24 shows "Not yet" (65/65 passed).

## Language Cleanup (2 languages only)
- **Removed Egyptian Arabic (`ar-EG`)**: Deleted `res/values-ar-rEG/`, removed `AppLanguage.AR_EG`, `egyptianSentences`, `lang_egyptian`, and the Egyptian option from Settings and Setup Wizard. Remaining languages: **Fusha** (`ar`, default) and **English** (`en`).
- **Safe migration**: `AppLanguage.fromTag("ar-EG")` / `"ar_EG"` maps directly to `AR_FUSHA` with zero crash or data loss. Updated `SPEC.md` and unit tests.

## Wake Sentence Normalization Fix
- Updated `WakeAlarmPolicy.normalizeForMatch` to also strip Arabic/ASCII punctuation and collapse space after standalone Arabic conjunction `و` (e.g. `"بوصل و تنظيم"` == `"بوصل وتنظيم"`). Added unit tests for exact, missing hamza, `ة`/`ه`, `و` spacing, trailing space, punctuation, and mismatch rejection.

## Done (Stage 3A + 3 Fixes)
- **Fix (1) Focus break coercion**: Coerced `breakDurationMinutes <= 0` to `5` in `ActiveFocusSessionEntity.toDomain()`, `FocusSessionRestore.computeRestoredState()`, and `ScheduleRepository.saveActiveFocusSession()`. Added regression test in `FocusSessionRestoreTest`.
- **Fix (2) Blocked-apps search**: Added `OutlinedTextField` search bar (by app label or package name, with clear button) in `BlockedAppsScreen`.
- **Fix (3) Category detection + user review**: Added `ApplicationInfo.category` hint (`CATEGORY_GAME` / `CATEGORY_SOCIAL`) in `AppCatalogLoader` plus expanded known Games/Social/Browser packages in `BlockingPolicy.guessCategory()`, and cleaned up the `loadLabel(pm)` warning. Users can tap any app's category chip in `BlockedAppsScreen` to change/save its category.
- **Prayer module (on-device, no network)**:
  - `PrayerTimeCalculator` (Egyptian General Authority of Survey default: Fajr 19.5°, Isha 17.5°; Shafi'i Asr) with DST section (`AUTO` / `SUMMER_PLUS_1` / `STANDARD`) and 12 Egyptian cities.
  - Auto location (`ACCESS_COARSE_LOCATION` requested only when enabling, with Arabic explanation dialog and manual-city fallback).
  - Protected window (default 20 min, adjustable 10–45 min), optional longer Friday Dhuhr window (default 45 min, adjustable 30–90 min), alert choice (`SOUND` / `VIBRATION` / `GENTLE_SILENT` / `OFF`), gentle missed reminder after window ends.
  - Blocking during protected time wired into `FocusAccessibilityService` via `PrayerProtectionPolicy`: `NORMAL` = reminder only, `STRICT` / `FULL` = blocks distracting apps (respecting family-allowed, never-blockable, and emergency exit).
  - Room v4 → v5 non-destructive `MIGRATION_4_5` adding `prayer_logs` table. "I prayed" button only (no proof claim). Missed-prayer preset reasons: necessary = 0 deduction, unimportant = `-5` stored in `pendingDeduction` for Stage 3B (no XP applied yet).
- **Wake-up alarm**:
  - `WakeAlarmPolicy`: random sentence per UI language (`ar` Fusha, `ar-EG` Egyptian, `en` English; avoids immediate repeat), normalized matching, snooze limit `2 × 5 min`, optional Fajr link with `-60..+60` offset.
  - `WakeAlarmSoundPlayer`: loops user-chosen alarm ringtone (`RingtoneManager.ACTION_RINGTONE_PICKER`) on `USAGE_ALARM` until the sentence is typed or snoozed.
  - `WakeAlarmReceiver` + `WakeAlarmScheduler` + `AlarmRescheduleReceiver`: full-screen intent with notification fallback; survives reboot/time/timezone changes and restores ringing state on app reopen.
- **Three languages**: All new strings added to `values/` (EN), `values-ar/` (Fusha), and `values-ar-rEG/` (Egyptian).
- **Unit tests**: Added `PrayerTimeCalculatorTest`, `PrayerProtectionPolicyTest`, `WakeAlarmPolicyTest`, plus `MIGRATION_4_5` (`MigrationTest`), category hints (`BlockingPolicyTest`), and break coercion (`FocusSessionRestoreTest`). 52/52 passed.

## Next (Stage 5 — after device test & approval)
- Optional read-only Google Classroom, local source upload, hybrid offline proof quiz, 7-day trial, Play Billing subscription.

## Known Minor Notes
- Adaptive vector launcher icons only (no legacy raster PNGs yet).
- Stage 3A real-device testing pending user verification.

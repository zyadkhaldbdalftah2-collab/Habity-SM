# Habity SM — Master Spec (Compact)

- **Name**: `Habity SM` (Store title: `Habity SM: Schedule Manager`). Never bare "Habity".
- **Audience**: Egyptian students (mainly lazy / heavy-gaming users).
- **Platform**: Native Android, Kotlin + Jetpack Compose, min API 29 (Android 10), package `com.habitysm.app`.
- **Architecture**: Room (local DB), AlarmManager (exact alerts), WorkManager (deferred work), foreground service only during active focus session. No AI keys in app; heavy AI via backend proxy. Google Play Billing for subscriptions only.

## Core Rules
- No ads. Never sell unblocking/escape. Everything free except AI features.
- Guest use, no account, no cross-device sync. Data stays on device.
- Analytics off by default; explicit opt-in only; anonymous aggregated data only.
- Request permissions only when needed with short Arabic explanation; app still schedules if denied.
- Never claim blocking is unbypassable. Emergency exit always exists.
- Calls, emergency numbers, and user-chosen family contacts are never blocked.

## UI & Identity
- Font: Cairo. Languages (2, switchable anytime in Settings & setup wizard): **Modern Standard Arabic / Fusha** (`ar`, default, RTL) and **English** (`en`, LTR). All UI copy, notifications, wizard, permission explanations, and task-start screens exist in both. (Egyptian dialect removed; legacy `ar-EG` migrates safely to Fusha.)
- Visual Identity (Stage 2A.1):
  - **Dark theme (default)**: multi-color gradient blend of deep teal (`#042F2E`), navy (`#0F172A`), and indigo (`#1E1B4B`) with soft coral/violet glows.
  - **Light theme**: pastel gradient background blending mint (`#ECFDF5`), sky (`#E0F2FE`), and pink (`#FCE7F3`); white/tinted cards per task type.
  - **Task-type colors**: study coral `#FB7185`, prayer gold `#F59E0B`, entertainment sky `#38BDF8`, sport green `#22C55E`, sleep violet `#A78BFA`, school teal `#14B8A6`, lesson blue `#2563EB`, personal/notes pink `#E879F9`.
  - **Accents**: current-task card teal-to-coral gradient; day/XP progress bars teal-sky-magenta gradient; Focus screen multi-color progress ring (teal/sky/magenta) + gradient primary button.
- Themes: Dark (default), Light, System. Adjustable font size. **Time format**: 12-hour (`صباحًا`/`مساءً`, `AM`/`PM`, default) or 24-hour, switchable in Settings.
- Logo: bell + check, `#0F766E` lines on `#F8F6EF`. No mascot.
- Bottom bar (5): Home, Schedule, Focus, Prayer, Rewards.
- Side drawer (10, icon + name + function): Home, Schedule, Focus, Prayer, Rewards, Reports, Sources & AI, Account, Settings, Personal Notes.
- Onboarding: exactly 3 screens, followed on first launch only by an optional **personalization wizard** (language, school days/times, wake/sleep, prayer protection toggle, default commitment, daily entertainment & study time, editable review before saving; skip leaves schedule empty; existing users offered once, never forced; reopenable from Settings).
- Home: current task first, then today's schedule.

## Feature Modules (Stages)
- **Stage 1A**: Foundation — project setup, identity/theme/RTL-LTR, 3-screen onboarding, navigation shell (5 bottom bar + 10 drawer), Settings (theme/lang/font size).
- **Stage 1B**: Tasks & Schedule — Room schema, CRUD, templates (school day/day off/exams), recurrence (daily/weekly/specific days, single-day edit), breaks (every 45m), pre-task alerts (10m default, sound/vibration/voice), task-start actions, postponement/swap limits (Normal 7 / Strict 5 / Full 2, max 5 swaps/wk), Full Commitment 1h edit lock, focus timer (pause/early finish/extension), unit tests.
- **Stage 2**: Blocking & Allowed Sources — blocked apps + categories, fixed allowed-sources list, link scoping, emergency exit (10s long press + reason).
- **Stage 3A**: Prayer & Wake-up (device-tested, `4cc1350`) — Egypt Survey default + DST section, auto/manual city, 20m adjustable protected prayer, "I prayed" button only, optional longer Friday window, gentle missed reminder, missed prayer preset reasons (necessary = no deduction; unimportant = deduction recorded for Stage 3B), wake alarm (user-chosen sound, random sentence by UI language with Arabic hamza/diacritics normalization, 2×5m snooze, optional Fajr link, reboot-safe).
- **Stage 3B / 4**: XP, Rewards & Reports (done, awaiting device test) — XP formula (incl. idempotent Stage 3A prayer deductions), earned play time (1/3 focus, 2h cap, extension & entertainment consumption), 5 badges, streak (1 grace day/wk), weekly report (Sat 00:00).
- **Stage 4A**: Privacy, Backup, App Lock & Support (done, awaiting device test) — SAF JSON backup/restore (atomic, validated, preview + confirm), two-step delete-all (`DELETE`/`حذف`), optional PIN (PBKDF2 salted hash) + 8-digit recovery code (shown once, salted hash, regenerated on use) + biometric lock (never blocks wake/task-start/prayer/focus actions), Privacy screen, support `mailto:` (`support@habitysm.app` placeholder).
- **Stage 4B**: Google Classroom read-only & Recovery-code export (done, awaiting device test) — `play-services-auth:21.3.0` AuthorizationClient with 2 read-only scopes only, Android Keystore AES/GCM token store (excluded from backups), approve-per-assignment → Study task (no duplicate on re-sync), plain-text recovery-code Save to file / Copy, Privacy Classroom section.
- **Stage 5**: Sources & AI — local source upload (PDF/DOCX/PPTX/images/links), hybrid offline proof quiz, 7-day trial, Play Billing subscription (EGP 49/mo, EGP 399/yr test).
- **Stage 6**: Release — AR/EN store assets, closed testing, replace support email placeholder.

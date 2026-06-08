# PulseLock — Project Memory

## What this app is
PulseLock is a native iOS + watchOS app that **blocks distraction apps (TikTok, Netflix, Instagram, etc.) and makes the user earn access through verified exercise**, using **Apple Watch heart rate** as the differentiator. "Earn your scroll."

Two modes:
- **Move & Watch (live):** an in-app feed plays only while the user's heart rate stays above their personal floor. Stop moving → it pauses. This is a *walled-garden* feed (our own content/player). It does NOT and cannot control the real TikTok/Netflix frame-by-frame.
- **Earn for Later (banked):** the user works out to bank minutes, then spends them on the *real* apps later via the Screen Time shield. Re-locks on a window/usage-threshold basis, not frame-by-frame.

## Tech stack
- **Language:** Swift. **UI:** SwiftUI.
- **iOS app target:** main UI, gating logic, Screen Time shield control.
- **watchOS companion target:** runs `HKWorkoutSession` + `HKLiveWorkoutBuilder`, reads live HR, streams to phone via **WatchConnectivity (WCSession)**.
- **Screen Time:** FamilyControls + ManagedSettings + DeviceActivity (shield extension target, added later).
- **Health data:** HealthKit (live HR during session; historical workouts for the History screen — duration, avg HR, calories).
- **Backend:** Supabase (Postgres + Auth). Auth = email + Sign in with Apple.
- **Subscriptions:** Apple In-App Purchase via **RevenueCat**; entitlement state synced to Supabase via webhook. (External Stripe link is a *later* US-only margin play, not v1.)
- **Storage in Xcode project:** None (no SwiftData/CoreData). Source of truth is HealthKit + Supabase.

## Architecture / data flow
- Watch is the **sensor**, phone is the **brain**: watch streams HR → phone runs "in zone? bank a minute? lock/unlock?" logic → phone toggles the ManagedSettings shield.
- Shield is enforced by **iOS itself** and persists even when our app is closed. We cannot prevent a user revoking Screen Time permission in Settings; detect it and respond behaviorally (break streak, etc.), don't pretend to block it.
- Only **one** `HKWorkoutSession` can run at a time. v1: user earns through *our* session (we can't read another app's live session at high frequency).
- Starting the workout launches **our own watchOS session** (records as a real workout in Health on finish). We do NOT remote-control Apple's native Workout app — no API for that.

## HR gating rules
- Gate on **% of Heart Rate Reserve (Karvonen)**, never absolute BPM.
  - MaxHR ≈ 208 − 0.7·age (Tanaka). RestingHR from HealthKit. HRR = Max − Resting.
  - Target = Resting + intensity%·HRR.
- **Move & Watch floor:** ~40% HRR (low Zone 2). **Banked "earning" floor:** ~50% HRR.
- **Grace buffer:** must miss floor for ~8–10s continuous before pausing; resume immediately on recovery (optical HR lags 10–30s).
- **Warm-up exemption:** first ~60–90s free while HR ramps.
- **Safety ceiling:** above ~85% HRR, stop rewarding and nudge to ease off. Daily earn cap + health disclaimer. Never incentivize redlining.
- **Anti-cheat:** corroborate HR with motion (CMMotionActivity + CMPedometer cadence) and on-wrist (HR freshness). Don't bank if HR is up but motion says stationary. Workout *type* selects which signal is used.
- **Earn ratio:** banked minutes = workout-zone time × ratio (start 2:1, tunable; consider scaling ratio with zone). This is the core economy lever.

## Screen flow (matches the v3 mockup)
Home (time-bank rings + two mode buttons + gated-apps list + history link)
→ Workout-type picker (mode pill + type list, type sets verification)
→ Live (Move & Watch: HR number recolors by zone, zone ladder, floor) OR Bank active (count-up **timer**, BPM/calories/earned tiles, in-zone status)
→ Allocate (pool vs split per app) [bank mode]
→ History (duration / avg HR / calories from HealthKit + minutes earned)
Plus: Manage apps (Apple FamilyActivityPicker — opaque tokens only) and a Paywall/trial screen.

## Design language
Warm editorial light + dark mode. Fonts: Fraunces (display) + Hanken Grotesk (UI). Zone color system: Z1 #5b9df9, Z2 #1fb890, Z3 #ffc23d, Z4 #ff7a45, Z5 #ff4e64. SF Symbols for icons (not emoji). Apple-Watch-clean, generous spacing, real soft shadows (no neon glow / glassmorphism). "Lock" name is stern — keep the UI warm and encouraging to balance it.

## Business model
- 7-day free trial → $4.99/month (auto-renewing subscription with a "Free" intro offer, configured in App Store Connect, managed by RevenueCat).
- Payment method required up front; one trial per Apple ID; disclose terms clearly at the paywall.
- Decide what free/expired users can still do (avoid "app does nothing" App Review rejection). Leaning freemium later; trial-then-paywall for v1.
- Apple takes 15% (Small Business Program). Add an annual plan post-launch.

## Build phasing (important — account constraints)
- **Free Personal Team (now):** build all SwiftUI screens, run on simulator + own devices, build the **watchOS HR pipeline** (HealthKit + WatchConnectivity work on free account).
- **Paid Apple Developer ($99/yr) required before:** Family Controls/Screen Time entitlement (must be *requested* from Apple), reliable App Groups across targets, TestFlight, IAP sandbox, App Store submission.
- Build order: (1) scaffold + screens, (2) watchOS live HR streaming to phone [riskiest, do early, free], (3) pay $99 + request Family Controls, (4) Screen Time shield + gating, (5) Supabase + RevenueCat + paywall, (6) History from HealthKit, (7) allocation/split.

## Hard constraints — do NOT suggest these
- Don't try to pause/control the real TikTok/Netflix frame-by-frame (impossible on iOS). Live continuous gating only works in our own in-app feed.
- Don't try to launch/remote-control Apple's native Workout app.
- Don't read which apps the user picked — FamilyActivityPicker returns opaque tokens only.
- Don't rely on the simulator for HR/Screen Time — those need a real device.
- Don't use Stripe for the in-app subscription on iOS (Apple IAP via RevenueCat).

## Conventions
- Target iOS 17+ / watchOS 10+ unless decided otherwise.
- Keep gating thresholds and the earn ratio in one config struct so they're easy to tune.
- Prefer small, testable components; this is a solo project (Logan), keep it maintainable.

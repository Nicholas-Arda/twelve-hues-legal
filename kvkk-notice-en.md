---
title: KVKK Information Notice
---

# KVKK Information Notice

Effective date: December 14, 2026

This notice is provided under Article 10 of Turkish Personal Data Protection Law No. 6698 ("KVKK") by Arda Şen ("Data Controller") for users of the Althea mobile application. Contact: support@ardasenn.com.

## 1. Data controller

Data Controller: Arda Şen. Contact email: support@ardasenn.com. We reply within 48 hours and finalize statutory requests within 30 days.

## 2. Personal data we process

- Identity and account data: random account ID, email address (when signing in with email code, Google or Apple), and optional name/profile photo link shared by Google if you choose Google sign-in.
- Visual and personal coloring data: up to 3 daylight selfies sent for color measurement, front photo sent when you use See it realistic, optional photo attached in stylist chat, measured skin/undertone/eye/hair values, season result, SHA-256 photo fingerprints and quiz answers (including gender preference).
- Wardrobe, chat and feedback data: wardrobe item names, hex colors, garment types, weather tags, outfit lists, stylist chat request dates and AI content reports you submit.
- Purchase and usage data: subscription plan (Plus/Max), purchase date, store purchase record via RevenueCat, one-way SHA-256 email hash for one-trial-per-email enforcement, and AI request token/image counts.
- Security, age check and optional analytics data: keyed IP hash (HMAC-SHA256) for daily rate limits, Play Integrity check token hash (Android), on-device age eligibility status (minimum 16; 18 in Brazil, India and China — raw birth year is never sent to our servers), and Firebase Analytics / Crashlytics diagnostics (only when enabled; off by default in EU/EEA/UK/CH and controllable in Settings).

## 3. Purposes and legal bases (KVKK Art. 5 & Art. 9)

- Explicit consent (KVKK Art. 5/1 and Art. 9): sending your selfies and optional chat/try-on photos to third-party AI providers located abroad for color analysis, realistic look rendering and photo-based stylist advice; collecting optional Firebase Analytics and Crashlytics telemetry. You may withdraw photo/AI consent anytime in Settings.
- Performance of a contract (KVKK Art. 5/2-c): creating and syncing your account, saving your color season, palette and wardrobe, and providing Plus/Max subscription allowances.
- Legal obligation and legitimate interest (KVKK Art. 5/2-ç, 5/2-f): age-gate compliance, abuse and rate-limit protection, reviewing reported AI content, and handling store refund disputes.

## 4. Service providers and cross-border transfers (KVKK Art. 9)

| Provider | Country / Region | Data transferred & purpose | Retention |
|---|---|---|---|
| Anthropic | United States | Selfies & quiz for color measurement; palette, wardrobe names, recent 10 chat messages & optional consented photo for stylist chat | Not stored on our server; standard API retention up to 30 days, no training by default |
| fal.ai | United States | Try-on photo and chosen hair/makeup hex codes for See it realistic (Plus/Max) | Sent with X-Fal-Store-IO: 0 (no storage); lifecycle expiry 60 seconds |
| OpenAI (via fal.ai) | United States | Try-on photo and color prompt processed by image model | Standard abuse-monitoring retention up to 30 days; no training by default |
| Supabase | European Union / United States | Account, email, color results, wardrobe, realistic request & chat message dates, usage records, AI reports, rate-limit hashes | Account data until deletion; inactive guests, realistic request & chat dates, AI reports, usage logs & expired rate records auto-deleted after 30 days |
| Resend | United States | Email address to deliver one-time sign-in codes | Transactional delivery logs per provider policy |
| RevenueCat | United States | Random account ID and store purchase receipts for subscription entitlements & refund support | Per subscription record and store compliance |
| Google LLC (Play, Sign-In, Firebase) | United States / Global | Android Play Integrity & Play Age Signals; optional Google Sign-In; optional Firebase Analytics (no AD_ID) & Crashlytics | Analytics up to 14 months; Crashlytics up to 90 days; Integrity token hashes 1–2 hours |
| Apple Inc. (App Store, Sign in with Apple, Declared Age Range) | United States / Global | Optional Apple Sign-In; App Store purchase verification; iOS Declared Age Range signal (on-device) | Per Apple privacy terms |

## 5. Retention, automatic 30-day deletion and account deletion

- Selfies and try-on photos are never stored on our server. Local copies stay only inside the app on your device.
- Automatic 30-day deletion: inactive guest accounts, realistic image request records (renders), stylist chat request dates (chat_messages), operational rate-limit records, AI reports, usage logs and expired integrity counters are automatically purged after 30 days. Keyed IP hashes and orphaned counter rows are cleared within 25 hours.
- Real deletion on account deletion: Settings > Delete my account immediately deletes your account, results, wardrobe, outfits, usage logs, AI reports and personal identifiers from our server, unlinks your user ID from trial records, and wipes all selfies, realistic looks, clothes photos, chat history and caches from your phone. Only anonymous daily cap timestamps (cleared within 25 hours) and the one-way trial email hash remain.

## 6. Your rights under KVKK Article 11

Under Article 11 of KVKK, you have the right to learn whether your personal data is processed, request information about it, learn the purpose of processing, know third parties in Türkiye or abroad to whom it is transferred, request correction of incomplete/inaccurate data, request deletion or destruction under Article 7, object to automated outcomes against you, and claim compensation for unlawful processing damages. You may also withdraw consent anytime in Settings and submit a complaint to the Turkish Personal Data Protection Authority (KVKK). Contact: support@ardasenn.com.

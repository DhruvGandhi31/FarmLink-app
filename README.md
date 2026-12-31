<div align="center">

# FarmLink

**A role-aware mobile marketplace that helps farmers sell or donate surplus produce to nearby charities before it spoils.**

<p>
  <img alt="platform: Android | iOS" src="https://img.shields.io/badge/platform-Android%20%7C%20iOS-2E7D32?style=flat-square">
  <img alt="languages: English | Chinese | Spanish" src="https://img.shields.io/badge/languages-English%20%7C%20Chinese%20%7C%20Spanish-1565C0?style=flat-square">
  <img alt="automated tests: 32" src="https://img.shields.io/badge/automated%20tests-32-6A1B9A?style=flat-square">
  <img alt="AI service: Cloud Run" src="https://img.shields.io/badge/AI%20service-Cloud%20Run-4285F4?style=flat-square">
</p>

<p>
  <img alt="React, TypeScript, Firebase, Python, FastAPI, PyTorch, Docker, Google Cloud and Node.js" src="https://skillicons.dev/icons?i=react,ts,firebase,python,fastapi,pytorch,docker,gcp,nodejs">
</p>

[Demo](#demo) · [Features](#key-features) · [Architecture](#architecture) · [AI service](#ai-estimate-service) · [Tech stack](#tech-stack) · [User guide](userguide/README.md)

</div>

Built by a team of four for the COMP5216 Mobile Computing unit at the University of Sydney (2026, Semester 2).

> [!NOTE]
> **About the code.** The source code is part of university coursework and is licensed for the unit, so it is not published. This repository contains the project write-up and demo media only. I am happy to walk through the codebase in an interview.

## Overview

Farmers publish surplus produce with photos, pickup details, deadlines and prices. Charities discover, claim and collect it, and the pickup is confirmed with a QR code. The main end-to-end flow:

```text
Farmer photo -> AI estimate -> farmer confirmation -> listing -> charity claim -> QR scan at pickup -> payment or donation -> outcome
```

Payments are a mock checkout, notifications are in-app while the app is open, and the AI estimate is advisory: the farmer always confirms it before anything is published.

## Demo

| 1. Photo and AI estimate | 2. Browse and claim | 3. Deal QR | 4. Confirm pickup |
| :---: | :---: | :---: | :---: |
| <img src="userguide/images/03-photo-ai-estimate.gif" alt="Farmer photographs produce and gets an AI estimate" width="200"> | <img src="userguide/images/05-browse-and-claim.gif" alt="Charity browses listings and claims one" width="200"> | <img src="userguide/images/06-deal-qr.gif" alt="Farmer opens the Deal QR" width="200"> | <img src="userguide/images/07-confirm-pickup.gif" alt="Charity confirms the pickup" width="200"> |

The [user guide](userguide/README.md) walks through every step.

## Key features

| Feature | Who | What it does |
| --- | --- | --- |
| Photo AI estimate | Farmer | Takes or picks a produce photo. A hosted AI service identifies the produce, rates freshness and suggests a shelf life, which the farmer confirms or edits. |
| Post surplus | Farmer | Publishes quantity, price or donation, pickup deadline and a GPS or map-pinned pickup location. Failed publishes are queued on the device and retried. |
| Browse and claim | Charity | Live list of available produce sorted by distance. Claiming is atomic, so only one charity can lock in a listing. |
| QR pickup | Both | A claim creates a one-off Deal QR. The farmer shows it at pickup and the charity scans it (or types its code) to verify the collection. |
| Payment or donation | Both | The charity completes a mock card payment, or the farmer marks the sale as a donation. The listing and transaction then complete together. |
| Chat and notifications | Both | Real-time chat with photo and PDF attachments, contact requests, and an in-app notification feed. |
| Profile, statistics and impact | Both | Profile with headshot, completed-sale statistics, community-impact totals, and English, Chinese or Spanish interface text. |

## My part

The team split the work by layer. I owned the functional and data layer and the AI service; teammates owned the screens.

- **Data layer.** Firebase Authentication with farmer and charity roles, typed Firestore repositories, and React hooks that subscribe to those repositories with real-time listeners and clean up on sign-out or account switch.
- **Security.** Firestore and Cloud Storage security rules, so access control is enforced on the server by role and participant rather than trusted to the UI.
- **Transactions.** Claim, QR pickup verification and payment or donation resolution, implemented as atomic Firestore transactions.
- **Reliability.** An on-device queue that keeps a failed publish and retries it on the next sign-in, plus network-state handling.
- **Notifications and media.** Notification events for chat, claims, cancellations, QR completion, payments and contact requests; image compression and Storage uploads.
- **AI estimate service.** I wrote the FastAPI service behind the photo estimate and deployed it on Google Cloud Run (details below).

The three UI areas (accounts and dashboards, listings and camera screens, transactions/chat/navigation) were built by my three teammates.

## Architecture

Screens never talk to Firebase directly. Calls go one way through four layers, and live updates come back along the same path:

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/architecture-dark.png">
  <img alt="FarmLink architecture: screens call hooks, hooks call repositories and services, and only that layer reaches Firebase Authentication, Cloud Firestore, Storage and the AI estimate service on Google Cloud Run. Live Firestore updates flow back to the screens." src="docs/architecture.png">
</picture>

- **Repositories** own every Firestore read and write and return typed documents.
- **Hooks** subscribe to the repositories with real-time listeners and expose loading and error state to the UI.
- **Screens** only render state and call hook actions.
- **Security rules** decide who may change what, so the client is not trusted.

## Mobile technologies

| Technology | Library | Where it is used |
| --- | --- | --- |
| Camera | `expo-camera`, `expo-image-picker`, `expo-image-manipulator` | Produce photo (captured or picked, then compressed) sent to the AI estimator. |
| QR code scanning | `expo-camera` (barcode scanning), `react-native-qrcode-svg` | The farmer shows the Deal QR and the charity scans it, or types the code, to verify pickup. |
| Geolocation and maps | `expo-location`, `react-native-maps` | Pickup location from GPS or a draggable map pin, distance sorting, directions in Apple Maps or Google Maps. |
| Mobile data network | `firebase`, `fetch` | Real-time Firestore listeners, photo uploads to Firebase Storage, and the photo upload to the Cloud Run AI estimator. |
| Network state | `expo-network` | Detects lost connectivity, shows an offline notice and blocks actions that need the network. |
| Local notifications | `expo-notifications` | Device alert for new in-app notifications while the app is open. |

## Data model

Six Firestore collections. All queries are single-field equality or `array-contains` filters, so no composite indexes are needed.

| Collection | Purpose |
| --- | --- |
| `users` | Profile, headshot, display name, `farmer` or `client` role, location, notification preferences. |
| `listings` | The surplus listing: produce, quantity, price or donation, deadline, pickup location, AI estimate fields, and status (`available`, `locked_in`, `completed`, `cancelled`). |
| `transactions` | Farmer and charity participants, linked listing, QR code and expiry, pickup verification, and payment status (`pending`, `paid`, `donation`). |
| `conversations` and `messages` | Participant-scoped chat with replies, attachments and unread counters. |
| `notifications` | Per-user in-app feed, including the initiating user's name and photo. |
| `contactRequests` | Participant-scoped requests to exchange contact details. |

Cloud Storage layout is also enforced by rules: listing photos (images under 10 MB, writable only by the owning farmer), chat attachments (images or PDF under 15 MB, writable only by the sender) and profile headshots (images under 700 KB, writable only by the user). All reads require sign-in.

## Integrity and security

- **Double-claim protection.** A claim updates the listing and creates its transaction in one Firestore transaction, and only succeeds while the listing is still `available`. Two charities claiming at once cannot both win.
- **QR pickup.** Verification checks the transaction, expiry, participant, QR value and linked listing. Only the charity can scan or enter the farmer's code. Pickup is recorded first, and the transaction stays locked until the charity resolves payment or donation.
- **Completion.** Payment or donation resolution completes the transaction and the listing together and creates the completion notifications.
- **Rules, not UI checks.** The security rules require a signed-in user, check the role, restrict profiles, notifications and conversations to their owners or participants, and only accept a claim, cancellation or completion when the listing and transaction documents agree.
- **Permissions.** Camera and location are requested only when needed, each with a fallback (gallery, typed QR code, typed address).
- **Secrets.** No secrets are committed. The AI service receives only produce photos.

## AI estimate service

I wrote the estimator as a separate Python/FastAPI service, because the PyTorch and Hugging Face models are too large to bundle into a mobile app.

- `POST /estimate` accepts a produce photo (multipart) and returns the detected produce, a freshness class, confidence values, a rule-based shelf-life estimate and an optional summary. `GET /health` reports whether the models are loaded.
- It combines a pretrained produce classifier and OpenAI's CLIP model for freshness (both via Hugging Face Transformers), then applies a rule-based shelf-life table. Shelf life is calculated, not generated.
- It is containerised with Docker and deployed on Google Cloud Run (2 vCPU, 4 GiB, scales to zero).
- Scale-to-zero means a cold start takes about 40-50 seconds, so the app pings the health endpoint when a farmer signs in, and the estimate is usually ready in seconds by the time they take a photo. If a request times out after 60 seconds, the app falls back to manual condition entry.
- No AI result publishes a listing: the farmer reviews and confirms every estimate. Estimates are approximate and are not food-safety advice.

## Edge cases handled

| Condition | Behaviour |
| --- | --- |
| No network | Already loaded data stays visible, a notice explains the connection is down, and posting, claiming, scanning and paying are blocked with a friendly message. A listing whose publish fails is kept on the device and retried on the next sign-in. |
| Location permission denied | The farmer can still type an address or drop a pin on the map, and charities can still browse and claim. |
| Camera permission denied | The photo flow offers the gallery instead, and QR scanning still accepts a typed code. |
| Double claim | Only the first of two simultaneous claims succeeds. |
| QR expiry | A Deal QR works until the end of the listing's deadline day (and for at least 24 hours after the claim). After that the scan is rejected with a message telling the charity to cancel the claim and contact the farmer. |
| AI cold start or timeout | The farmer enters the condition manually. |

## Feature status

| Feature | Status | Notes |
| --- | --- | --- |
| Authentication and role-aware access | Working | Email/password sign-up and sign-in persist a farmer or charity role. Protected routes respond to the role. |
| Listing creation and retry | Working | Capture or pick a photo, review the estimate, publish, and retry a publish that failed because of connectivity. |
| AI condition estimate | Working | Requires farmer confirmation. Falls back to manual entry on timeout or error. |
| Discovery, location, claim and cancellation | Working | Live listings, distance sorting, atomic claim, cancellation of eligible transactions. |
| Transactions and QR collection | Working | Unique QR per claim, scanned or typed by the charity only. |
| Payment and donation | Partly working | The card payment is a mock: no card details are sent to a payment provider. |
| Chat and attachments | Working | Real-time conversations, unread counts, image and PDF attachments. |
| Notifications | Working (in-app) | Real-time feed and a local alert while the app is open. Push delivery while the app is closed is not part of this release. |
| Profiles, statistics, impact, localisation | Working | English, Chinese and Spanish. |
| Geofenced check-in, subsidy workflow, remote push, real payments | Not in this release | Future work. |

## Design, accessibility and performance

- **Design.** The app follows the paper-prototype journey (post, browse, claim, collect), with changes justified by a Think Aloud study: role choice at sign-up, the photo and AI estimate split from the listing form, distance and deadline made prominent on listing cards, a dedicated Pickups screen, and pickup verification separated from the payment or donation decision.
- **Accessibility.** Interactive elements and images carry accessibility labels, roles and state. The interface is available in English, Chinese and Spanish. Every loading, empty, offline and error state has a plain-language message, and buttons and tabs have text labels rather than icons alone.
- **Performance.** Photos are compressed on the device before upload, long lists use `FlatList` and memoised cards, listings render incrementally, and every Firestore listener is unsubscribed when a screen unmounts or the account changes.

## Tech stack

| Area | Technology |
| --- | --- |
| **App** | ![React Native 0.86](https://img.shields.io/badge/React%20Native%200.86-20232A?style=for-the-badge&logo=react&logoColor=61DAFB) ![React 19](https://img.shields.io/badge/React%2019-20232A?style=for-the-badge&logo=react&logoColor=61DAFB) ![Expo SDK 57](https://img.shields.io/badge/Expo%20SDK%2057-000020?style=for-the-badge&logo=expo&logoColor=white) ![Expo Router](https://img.shields.io/badge/Expo%20Router-000020?style=for-the-badge&logo=expo&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white) |
| **Backend services** | ![Firebase Authentication](https://img.shields.io/badge/Firebase%20Authentication-DD2C00?style=for-the-badge&logo=firebase&logoColor=white) ![Cloud Firestore](https://img.shields.io/badge/Cloud%20Firestore-DD2C00?style=for-the-badge&logo=firebase&logoColor=white) ![Firebase Storage](https://img.shields.io/badge/Firebase%20Storage-DD2C00?style=for-the-badge&logo=firebase&logoColor=white) |
| **AI service** | ![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white) ![Uvicorn](https://img.shields.io/badge/Uvicorn-4051B5?style=for-the-badge) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white) ![Hugging Face Transformers](https://img.shields.io/badge/Hugging%20Face%20Transformers-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black) ![Pillow](https://img.shields.io/badge/Pillow-3776AB?style=for-the-badge) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white) ![Google Cloud Run](https://img.shields.io/badge/Google%20Cloud%20Run-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white) |
| **Maps** | ![Google Maps](https://img.shields.io/badge/Google%20Maps-4285F4?style=for-the-badge&logo=googlemaps&logoColor=white) ![Apple Maps](https://img.shields.io/badge/Apple%20Maps-000000?style=for-the-badge&logo=apple&logoColor=white) ![OpenStreetMap](https://img.shields.io/badge/OpenStreetMap-4E8A3E?style=for-the-badge&logo=openstreetmap&logoColor=white)<br>`react-native-maps` (Google Maps on Android, Apple Maps on iOS), OpenStreetMap WebView fallback on Android |
| **Tooling** | ![ESLint](https://img.shields.io/badge/ESLint-4B32C3?style=for-the-badge&logo=eslint&logoColor=white) ![Prettier](https://img.shields.io/badge/Prettier-F7B93E?style=for-the-badge&logo=prettier&logoColor=black) ![Node test runner](https://img.shields.io/badge/Node%20test%20runner-417E38?style=for-the-badge&logo=nodedotjs&logoColor=white) |

## Testing

The project has 32 automated tests (14 unit tests and 18 localisation and flow tests), run with the Node test runner, plus a written manual test plan covering the Firebase and device flows, including a two-account smoke test.

## AI usage declaration

OpenAI Codex (ChatGPT app) and Claude were used throughout the project, including coding, debugging, testing support, documentation and wording. The team reviewed, adapted and verified the results, kept responsibility for design and technical decisions, and checked the final implementation through code inspection and automated and manual testing.

The runtime AI feature is separate from development assistance. The estimator uses the configured produce and freshness models, and no AI result publishes a listing without farmer review and confirmation.

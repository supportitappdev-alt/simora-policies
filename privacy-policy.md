# Privacy Policy — Simora

_Last updated: 3 December 2026 (credits)_

Simora ("the app", "we") lets you practise taking a medical history by talking to AI-simulated patients and getting AI feedback. This policy explains what data the app handles, why, and the choices you have. See also our [Terms of Use](terms.html).

**Contact:** supportitappdev@gmail.com

## 1. Data we collect

| Data | Why | Where it is stored |
|---|---|---|
| **Google account basics**: your name, email address, profile photo link and a Firebase user ID, provided when you sign in with Google | To create your account and keep your practice history private to you | Google Firebase Authentication, and a small profile (name, email, photo link, last day you used the app) in Google Cloud Firestore |
| **Practice sessions**: which patient case you practised, the conversation (your questions and the patient's replies), the diagnosis you gave, and the score and feedback | To show your history, scores and progress, and to keep them across phones | Google Cloud Firestore, linked to your account. Sessions with fewer than 3 questions are not saved |
| **What you say or type during a session**: your questions, your diagnosis, and the conversation so far | So the AI can answer as the patient and then score the consultation | Sent to **Google Gemini** (via Firebase AI Logic) while you practise. The cases are fictional: please don't type real patients' details or your own health information |
| **Voice (only when you use the microphone)**: what you say to the patient | To let you talk instead of type | Your phone's own speech service (Google's on most Android phones) turns your words into text and gives the app only that text, which is then handled like anything you type. The app does not record or store audio. Patient replies are read aloud by your phone's own text-to-speech |
| **Reported replies (only when you report one)**: the patient reply you reported, which case it came from, your user ID and the time | So the developer can fix cases or AI behaviour that went wrong | Google Cloud Firestore. Only the developer can read reports |
| **Credits (when the app offers them)**: your credit balance, how many credits each session used, credits you were given (for example free credits or for watching a video), and your Google Play purchases of credit packs (order ID, product, date) | To let you buy and spend credits for practice sessions, and to restore them on a new phone | With your account in Google Cloud Firestore. **Payments are processed by Google Play: we never see or store your UPI, card or bank details** |
| **Free-credit check (when the app offers credits)**: a one-way hash (SHA-256) of your Google email address, made on your phone | So free sign-up credits are given only once per Google account, even if an account is deleted and created again | Google Cloud Firestore. It contains no readable email and is **kept after you delete your account**, only for this check |
| **Advertising (when the app shows ads)**: your phone's **advertising ID**, your IP address (from which an approximate location can be inferred), phone model, Android version, app version, and how you interact with ads (shown, tapped, watched) | To show ads, to give credits for videos you choose to watch, to measure ads and prevent ad fraud | Collected by **Google AdMob**. AdMob never receives your conversations, scores, feedback or account details |
| **Crash reports and usage analytics**: when the app crashes, the error, app version, phone model and Android version; usage events such as app opens, screens viewed, sessions started and finished, with a random app-instance ID | To find and fix crashes and understand which features help | **Google Firebase Crashlytics** and **Google Analytics for Firebase**. They don't include your conversations, scores, feedback or account details |
| **App preferences on the phone**: theme, hands-free setting, the voice chosen for each patient, and a cached copy of your history | To make the app work as you set it up and open quickly | On your phone only |

Apart from what Google AdMob collects to show ads (above), we do **not** collect your location, contacts, photos or payment details.

## 2. How we use data

Only to provide the app's features: the simulated patients, scoring and feedback, your history and progress, credits, and syncing to your account. Crash reports and analytics are used only to keep the app working and to improve it. The developer has an admin view that lists accounts (name, email, last day used) and practice sessions, and shows reported replies. It is used only to keep the cases and the AI working well, to answer your requests, and to delete data when you ask. We do **not** sell your data or share it with anyone for marketing; ads are shown by Google AdMob as described in section 3.

## 3. Sharing

Your data is processed by **Google Firebase** (Authentication, Cloud Firestore, Firebase AI Logic, Crashlytics and Google Analytics for Firebase), which stores and processes it on our behalf. Conversations are processed by **Google Gemini** to play the patient and to score the consultation. To protect your account from fake or modified copies of the app, **Firebase App Check** asks **Google Play Integrity** to confirm that requests come from the genuine app on a real device. Credit purchases are handled by **Google Play**. See Google's privacy policy: https://policies.google.com/privacy

**Ads.** When the app shows ads, they come from **Google AdMob**, which uses the data listed in section 1, including your advertising ID, to choose and measure ads; ads may be personalised unless you opt out. Where the law requires it (for example in the EEA and the UK), the app first shows Google's consent form. You can reset or delete your advertising ID, or opt out of personalised ads, in your phone's **Settings → Google → Ads** (or **Settings → Privacy → Ads**). How Google uses this data: https://policies.google.com/technologies/partner-sites

We share data with no one else, except if required by law.

## 4. Security

Data is sent over encrypted connections (HTTPS/TLS). Firestore security rules allow only your signed-in account to read or write your own sessions; the exception is the developer's admin access described in section 2.

## 5. Retention and deletion

Your data is kept while your account exists. You can delete any saved session in the app (History → open the session → Delete). To delete your account and **all** its data, follow the steps on the [Delete your account page](delete-account.html). Deletion is permanent and cannot be undone.

## 6. Permissions the app uses

- **Microphone and speech recognition**: to talk to the patient. Only used while you are in a session and tap the microphone.
- **Internet**: to sign in, talk to the AI and save your history.
- **Advertising ID**: used only by Google AdMob to show ads and reward videos (section 3).
- **Billing**: to buy credit packs through Google Play.

## 7. Children

The app is meant for medical and nursing students and professionals. It is not directed to children under 13 and we do not knowingly collect their data.

## 8. Changes

We may update this policy. The "Last updated" date above shows the latest version.

## 9. Contact

Questions or requests: supportitappdev@gmail.com

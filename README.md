# ThesisVault 🎓

**A smart project-guidance app for colleges: one place where project guides and student teams share reports, deadlines, reviews, source code and chat, with an AI viva coach built in.**

ThesisVault is a native Android app built with **Kotlin, Jetpack Compose (Material 3) and Firebase**. It replaces scattered WhatsApp groups, email attachments and pen-drive submissions with a single real-time workspace for final-year and mini projects.

---

## ✨ Features

### 👩‍🏫 For Professors (Guides)
- **Project folders:** create a project, add the team by college email, mark favourites, filter by upcoming deadlines.
- **Deadlines with agenda:** each milestone has a topic, agenda and due date, with a timeline view and countdowns.
- **In-app report review:**
  - Open the student's report PDF inside the app.
  - Type mistakes and changes in a floating window; the page number fills in automatically.
  - Generate a clean **review PDF** and send it to the team for correction.
- **Private notes:** notes only the guide can see.
- **Secure source-code access:** request the team's source ZIP. Access works only after a student approves, and **auto-locks after 7 days**, with the days left shown.
- **3-day deadline reminders** and push notifications.

### 👨‍🎓 For Students
- Projects appear automatically when the guide adds your **college email** (`@dsatm.edu.in`).
- Submit the **report PDF**, **source code ZIP** and **GitHub repo link**, with upload progress.
- **Grant or deny** the guide's source-code access request.
- See guide reviews ("N to fix") and mark **Corrections done**.

### 💬 Team Chat
- Real-time, messenger-style group chat per project.
- **Photos, documents and voice notes.**
- **@mentions** with suggestions, message tags (Bug / Review Needed / Deadline), and read receipts (sending ⏱ / sent ✓ / read ✓✓).

### 🤖 AI Viva Coach
- Reads your project report on the phone and uses **Google Gemini** to generate 12 likely viva questions (Basic / Technical / Tricky), each with a model answer and a tip.
- **Practice mode** hides answers until you tap.
- Works offline with a built-in question bank when AI isn't available.

### 🔐 Authentication
- Sign in / Sign up with **email or phone + password**, **phone OTP**, or **Google sign-in**.
- **Forgot password** with an email OTP (or Firebase reset link).
- Professors are verified against an admin-managed allow-list; students must use the college email domain.

### 🎨 UI
- Dark **radium-blue** theme with an animated 3D **Flow Wave** particle background.
- Frosted-glass cards, a **radium light burst on every tap**, and an animated intro video.
- Bottom bar: Home · Viva Coach · Profile.

---

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| Language | Kotlin 2.1 |
| UI | Jetpack Compose, Material 3, Navigation Compose |
| Architecture | MVVM + Repository, StateFlow, Coroutines |
| Backend | Firebase Authentication, Cloud Firestore, Cloud Storage, Cloud Messaging, Cloud Functions (Node.js) |
| Background work | WorkManager |
| AI | Google Gemini API (REST) |
| PDF | Android PdfRenderer (viewing), PdfDocument (review PDF), PdfBox-Android (text extraction) |
| Other | Coil, Credential Manager, Accompanist Permissions, MediaRecorder |

---

## 🏗 Architecture

```
Compose UI  →  ViewModel (StateFlow)  →  Repository  →  Firebase / Gemini
     ↑                                                        |
     └──────────── live updates (Firestore listeners) ────────┘
```

- **Real time:** Firestore snapshot listeners push changes to every phone instantly.
- **Offline-ready:** persistent Firestore cache; messages sync when back online.
- **Secure by design:** Firestore and Storage **security rules** enforce roles, the college domain and the 7-day source-code lock on the server.

---

## 📁 Project Structure

```
app/src/main/java/com/projectguide/app/
├── data/model/          # Data classes (Project, Milestone, ChatMessage, Review, ...)
├── data/repository/     # Firebase + Gemini access (Auth, Project, Chat, Storage, Review, Viva)
├── viewmodel/           # Screen state and logic
├── ui/screens/          # auth, professor, student, chat, shared (review), viva
├── ui/components/       # Flow Wave background, glass cards, PDF viewer, tap light, bottom bar
├── ui/theme/            # Radium-blue colours, typography, animations
├── worker/              # Deadline reminders (WorkManager)
├── service/             # Firebase Cloud Messaging
└── utils/               # Validators, PDF generation, voice recorder, config
firebase/                # firestore.rules, storage.rules, indexes
functions/               # Cloud Functions: email OTP, push notifications, reminders, auto-lock
```

---

## 🚀 Getting Started

### Prerequisites
- Android Studio (Ladybug or newer), with the bundled JDK 21
- A Firebase project
- Android device or emulator, Android 8.0 (API 26)+

### Setup
1. **Clone the repo**
   ```bash
   git clone https://github.com/<your-username>/ThesisVault.git
   ```
2. **Firebase**
   - Add an Android app with package `com.projectguide.app` and download `google-services.json` into `app/`.
   - Enable **Authentication** → Email/Password, Phone, Google.
   - Add your **SHA-1 and SHA-256** fingerprints in Project settings.
   - Create **Firestore** and publish `firebase/firestore.rules`.
   - *(Blaze plan)* Enable **Storage** and publish `firebase/storage.rules`.
   - Add professor emails to the `allowedProfessors` collection.
3. **Gemini API key (optional, free)**: get a key at [Google AI Studio](https://aistudio.google.com) and add it to `local.properties`:
   ```properties
   GEMINI_API_KEY=your_key_here
   ```
4. **Cloud Functions (optional, Blaze plan)**: copy `functions/.env.example` to `functions/.env`, fill in the Gmail SMTP details, then run:
   ```bash
   cd functions && npm install && cd ..
   firebase deploy --only functions
   ```
5. Open the project in Android Studio, **Sync Gradle**, and **Run** ▶️

> 🔒 `google-services.json`, `local.properties` and `functions/.env` hold secrets and are excluded by `.gitignore`. Never commit them.

---

## 📌 Notes
- On the free Spark plan, Auth, Firestore, chat text, reminders and the Viva Coach work. File uploads, Cloud Functions and real SMS OTP need the Blaze plan. Phone OTP can be tested with Firebase test numbers.
- Reports must be PDFs to open in-app.

---

## 🔮 Future Scope
- Free storage option (Supabase / Cloudinary)
- Move the Gemini key to a Cloud Function
- Plagiarism check and project analytics for the department
- Viewing `.docx` reports in-app
- Web dashboard for HODs

---

## 👨‍💻 Author
Devika R, BE Computer Science & Engineering, DSATM
---

⭐ If you found this project useful, give it a star!

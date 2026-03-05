# Xchange (Front-end Prototype)

This is a **pure HTML/CSS/JS prototype** for the Xchange learning + exchanging platform.
It uses **localStorage** as a fake database and includes **3 demo accounts**.

## Demo accounts
- Student: **student1 / pass123**
- Teacher: **teacher1 / teach123**
- Teacher & Student (Exchange enabled): **hybrid1 / hybrid123**

## Pages
- `index.html` – Home (Overview + Features)
- `how-it-works.html` – User guide
- `skills.html` – Learn + Exchange browsing
- `upgrade.html` – Plans, upgrade to Creator (demo), choose coin pack
- `transaction.html` – Transaction page (bank transfer / QR / visa) → Purchase adds coins
- `login.html` – Demo login
- `profile.html` – Edit profile, view enrollments (requires login)
- `groups.html` – Learning groups for video courses (requires login)
- `video.html` – Demo video viewer (requires login)
- `chat.html` – Chat (requires login)
- `dashboard.html` – Teacher dashboard (requires teacher or teacher_student)

## Run locally
Open `index.html` in a browser.

Tip: For best results, use a local server (VS Code Live Server), but it also works by double-clicking `index.html`.

## Notes
- All data is saved in your browser only (localStorage).
- Upgrading plan & purchasing coins happen instantly for demo.

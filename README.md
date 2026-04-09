# 🏆 Conquer Daily — Sobriety & Habit Tracker App

> A compassionate mobile app that helps users reclaim their lives one day at a time — tracking sobriety streaks, building healthy habits, and celebrating every milestone.

---

## 📱 Screenshots

> _Add screenshots here once the app is running — use `![screenshot](./assets/screenshot.png)`_

---

## 🚀 Features

- ✅ **Sobriety streak tracker** — tracks days, weeks, and months sober with visual milestones
- 📓 **Daily journal** — log moods, triggers, and wins each day
- 🔔 **Push notifications** — gentle daily reminders to check in and stay on track
- 📊 **Progress dashboard** — visualise your journey with streak charts and habit graphs
- 🎯 **Goal setting** — set personal milestones and celebrate when you hit them
- 🔒 **Local-first & private** — all data stored on-device, no account required

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Mobile Frontend | React Native |
| Navigation | React Navigation |
| State Management | React Context API |
| Backend/API | Node.js + Express.js |
| Database | SQLite (local) |
| Notifications | Expo Notifications |
| Version Control | Git + GitHub |

---

## 🏗️ Project Structure

```
conquer-daily/
├── src/
│   ├── components/        # Reusable UI components
│   ├── screens/           # App screens (Home, Journal, Progress, Settings)
│   ├── context/           # Global state management
│   ├── hooks/             # Custom React hooks
│   ├── utils/             # Helper functions (date calc, streak logic)
│   └── navigation/        # React Navigation config
├── backend/
│   ├── routes/            # Express API routes
│   ├── controllers/       # Business logic
│   └── db/                # SQLite database setup
├── assets/                # Images, icons, fonts
├── App.js
└── README.md
```

---

## ⚙️ Getting Started

### Prerequisites

- Node.js v18+
- npm or yarn
- Expo CLI (`npm install -g expo-cli`)
- Android Studio or Xcode (for emulator) OR Expo Go app on your phone

### Installation

```bash
# Clone the repository
git clone https://github.com/mohapimohoto/conquer-daily.git
cd conquer-daily

# Install dependencies
npm install

# Start the app
npx expo start
```

### Running the Backend

```bash
cd backend
npm install
node server.js
```

The API will run on `http://localhost:3000`

---

## 🧪 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/streak` | Get current streak data |
| `POST` | `/api/checkin` | Submit daily check-in |
| `GET` | `/api/journal` | Fetch journal entries |
| `POST` | `/api/journal` | Create new journal entry |
| `GET` | `/api/milestones` | Get achieved milestones |

---

## 💡 Why I Built This

Sobriety is one of the hardest journeys a person can take. I wanted to build something that feels encouraging rather than clinical — an app that celebrates progress instead of just counting days. This project also gave me the opportunity to build a full mobile + backend stack from scratch and solve a real human problem with technology.

---

## 🗺️ Roadmap

- [ ] Cloud sync with user accounts
- [ ] Community/peer support feature
- [ ] Therapist-approved coping strategies library
- [ ] Apple Watch / Wear OS widget
- [ ] Dark mode

---

## 🤝 Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss what you'd like to change.

---

## 📄 License

[MIT](./LICENSE)

---

## 👤 Author

**Mohapi Mohoto**
- LinkedIn: [linkedin.com/in/mohapimohoto](https://www.linkedin.com/in/mohapimohoto)
- Email: mohotomohapi@gmail.com
- GitHub: [@mohapimohoto](https://github.com/mohapimohoto)

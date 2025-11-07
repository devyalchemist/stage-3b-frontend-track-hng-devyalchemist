# 📝 Todo App

_A beautiful, real-time, and feature-rich Todo List application built with React Native (Expo) and Convex._

This application offers a modern task management experience with **real-time synchronization**, **drag-and-drop sorting**, **light/dark themes**, and **offline support** — all wrapped in an elegant and intuitive UI.

---

## 🚀 Features

- ⚡ **Real-time CRUD Operations** — Instantly create, read, update, and delete todos with Convex real-time syncing.
- 🧩 **Drag & Drop Sorting** — Reorder tasks smoothly with `react-native-draggable-flatlist`.
- 🌗 **Light & Dark Themes** — Adaptive themes that respect your system preferences.
- 🔍 **Search & Filtering** — Find todos quickly and filter by “All,” “Active,” or “Completed.”
- 📶 **Offline Support** — Detects offline status and keeps your tasks safe.
- 🎨 **Polished UI/UX** — Intuitive design with consistent and accessible components.
- 🔔 **Toast Notifications** — Get immediate visual feedback when you add, edit, or delete a task.

---

## 🧰 Tech Stack

| Layer          | Technology                                                                            |
| :------------- | :------------------------------------------------------------------------------------ |
| **Frontend**   | React Native (Expo) + TypeScript                                                      |
| **Backend**    | Convex (real-time database)                                                           |
| **Navigation** | Expo Router                                                                           |
| **UI / UX**    | `react-native-draggable-flatlist`, `react-native-toast-message`, custom UI components |

---

## 🛠️ Getting Started

### ✅ Prerequisites

Make sure you have these installed:

- **Node.js** (LTS version recommended)
- **npm** or **yarn**
- **Expo CLI**
  ```bash
  npm install -g expo-cli
  ```

📦 Installation

Clone the repository:

git clone https://github.com/your-username/todo-app.git
cd todo-app

Install dependencies:

npm install

🔗 Backend Setup (Convex)

Create a Convex project

Sign up or log in at convex.dev
.

Create a new project in your Convex dashboard.

Deploy your backend functions

npx convex deploy

Configure Convex URL

Copy your project’s Convex URL from the dashboard.

Open app/\_layout.tsx and replace:

const convexurl = "YOUR_CONVEX_URL";

▶️ Running the App

Start the development server:

npm start

Then choose how to run:

📱 Scan the QR code with Expo Go (Android/iOS).

🧩 Run on Android emulator → press a.

🍎 Run on iOS simulator → press i.

Run directly on specific platforms:

npm run android
npm run ios
npm run web

📁 Project Structure
.
├── app/ # Main screens and navigation (Expo Router)
├── assets/ # Static assets (fonts, images)
├── components/ # Reusable UI components
├── constants/ # Theme settings and constant values
├── convex/ # Convex backend functions and schema
├── hooks/ # Custom React hooks
├── scripts/ # Helper scripts
├── README.md # Project documentation
└── package.json # Dependencies and scripts

# Alan

ALAN - Smart AI Platform 🤖
ALAN is a comprehensive smart platform designed for price comparison and service analysis. The project integrates a mobile/web application with an AI-driven "Price Radar" module to deliver real-time insights and recommendations.

🚀 Live Demo
Full App (FlutterFlow): https://alan-fxet9l.flutterflow.app/

Price Radar (React + AI): https://price-radar-alpha.vercel.app/

✨ Key Modules & Features
1. Core Platform (Mobile/Web)
Authentication: Secure user onboarding via Firebase Auth.

Architecture: Scalable UI components with smooth navigation.

Database: Real-time data management using Firestore.

Responsive Design: Adaptive layouts for both Mobile and Web views.

2. Price Radar (AI Integration)
AI Analysis: Image and text processing using Gemini AI.

Smart Ranking: Localized search logic to filter results by price and city.

Interactive UI: Dynamic dashboard built with React for high-performance data rendering.

🛠️ Technologies Used
Frontend: Flutter / Dart (FlutterFlow), React.js.

Backend: Firebase (Firestore, Auth, Hosting).

Intelligence: Gemini AI API.

Styling: Tailwind CSS / Custom UI Frameworks.

📁 Project Structure
Plaintext

alan-platform/
├── flutter-app/             # Main application codebase
│   ├── lib/
│   ├── firebase/            # Database rules and cloud functions
│   └── assets/
├── price-radar-web/         # React-based AI module
│   ├── src/
│   │   ├── components/      # UI components (Cards, Search, Radar)
│   │   ├── services/        # Gemini AI integration logic
│   │   └── hooks/           # Custom React hooks for data fetching
│   └── public/
├── README.md
└── package.json

⚙️ Setup & Installation
 Open the project in FlutterFlow or clone the flutter-app directory and run flutter pub get.

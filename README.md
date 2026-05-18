# 🌿 AgroSense — Smart Agriculture & AI Decision Support System

<p align="center">
  <img src="https://easydrawingguides.com/wp-content/uploads/2024/06/Plant_plant-drawing-tutorial.png" alt="AgroSense Logo" width="120px" height="120px" style="border-radius: 50%; box-shadow: 0px 4px 20px rgba(0, 0, 0, 0.15);" />
</p>

<p align="center">
  <strong>Empowering farmers with state-of-the-art AI-driven insights, multi-lingual consultations, and precise analytical tools.</strong>
</p>

<p align="center">
  <a href="https://nextjs.org"><img src="https://img.shields.io/badge/Framework-Next.js%2015-000000?style=for-the-badge&logo=nextdotjs" alt="Next.js 15" /></a>
  <a href="https://react.dev"><img src="https://img.shields.io/badge/Library-React%2018-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React 18" /></a>
  <a href="https://firebase.google.com"><img src="https://img.shields.io/badge/Database-Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" alt="Firebase" /></a>
  <a href="https://aistudio.google.com"><img src="https://img.shields.io/badge/AI_Engine-Google_Genkit-4285F4?style=for-the-badge&logo=google&logoColor=white" alt="Google Genkit & Gemini" /></a>
  <a href="https://www.typescriptlang.org"><img src="https://img.shields.io/badge/Language-TypeScript-3178C6?style=for-the-badge&logo=typescript" alt="TypeScript" /></a>
</p>

---

## 📖 Introduction

**AgroSense** is a comprehensive, intelligent agricultural decision support application designed to optimize farming practices, mitigate crop losses, and maximize yields. Leveraging the power of **Google Genkit AI**, **Gemini API**, and a robust **Firebase** real-time ecosystem, AgroSense provides farmers with actionable, localized advice, advanced crop diagnostics, and soil health analysis.

To ensure deep accessibility, AgroSense features **complete localization in English and major regional Indian languages**, breaking technological barriers for farmers in rural regions.

---

## 🛠️ Tech Stack & Architecture

```mermaid
graph TD
    A[Farmer / Web Client] -->|Next.js 15 & Tailwind UI| B[React 18 Frontend]
    B -->|State Management & Localization| C[Zustand & i18n Locales]
    B -->|User Auth & Forms| D[Firebase Auth & React Hook Form]
    B -->|AI Request Trigger| E[Google Genkit AI Engine]
    E -->|Custom Structured Flows| F[Google Gemini API]
    E -->|Image / Vision Input| G[Crop Disease Classifier]
    B -->|Live Weather Sync| H[OpenWeatherMap API]
    B -->|Farmer Analytics & Profile| I[Cloud Firestore]
```

### Core Technologies:
*   **Frontend Framework:** Next.js 15.3 (utilizing the App Router and Turbopack for optimal performance).
*   **Styling:** Tailwind CSS with premium dark-mode support and custom animations (`tailwindcss-animate`).
*   **Design System:** [shadcn/ui](https://ui.shadcn.com/) configured with custom HSL variables and fully customizable Lucide icons.
*   **AI SDK & Integration:** Google Genkit AI Engine with `@genkit-ai/google-genai` powering custom structured data flows.
*   **Database & Auth:** Firebase Web SDK v11 (Firestore DB, Firebase Authentication, and Firebase App Hosting support).
*   **State & Utilities:** Zustand (client-side state machine), React Hook Form, and Zod (runtime validation schemas).

---

## 🌟 Core Modules & Features

| Module | Icon | Description | Tech Used |
| :--- | :---: | :--- | :--- |
| **AI Farmer Assistant** | 🧠 | 24/7 conversational agricultural consultant answering questions about crops, organic pest control, and farming schedules. | Genkit `aiFarmer` flow, Gemini |
| **Crop Disease Detection** | 🩺 | Analyze plant foliage images via a computer vision flow to diagnose pathogens, pests, or nutrient deficiencies and suggest remedies. | Genkit `detectCropDisease` flow, Vision AI |
| **Crop Recommendation** | 🌾 | Recommends optimal crops to cultivate based on Nitrogen (N), Phosphorus (P), Potassium (K) mineral counts, and local soil characteristics. | Genkit `cropRecommendation` flow |
| **Soil Nutrient Analysis** | 🌱 | Analyzes current soil composition metrics and generates tailored fertilization and correction advice. | Genkit `soilNutrientAnalysis` flow |
| **Weather & Farming Alerts** | 🌦️ | Correlates real-time localized weather forecasts with agricultural advice (optimal times for pesticide spraying, irrigation, or harvesting). | OpenWeatherMap API + Genkit |
| **Yield Prediction** | 📊 | Predicts harvesting yield estimations based on regional trends, environmental parameters, and moisture metrics. | Genkit `yieldPrediction` flow |

---

## 🔊 Multilingual Support (i18n Localization)

AgroSense believes in equal opportunities for all farmers. The entire dashboard, application interface, and AI advice flows support 7 major languages:

*   🌐 **English** (EN)
*   🧡 **Hindi** (HI) — हिंदी
*   💛 **Kannada** (KN) — ಕನ್ನಡ
*   💙 **Malayalam** (ML) — മലയാളം
*   💜 **Marathi** (MR) — मराठी
*   ❤️ **Tamil** (TA) — தமிழ்
*   💚 **Telugu** (TE) — తెలుగు

Translation files are systematically managed as JSON dictionaries inside the [src/lib/locales](file:///e:/AgroSense_Project/src/lib/locales) directory.

---

## 📂 Project Structure

```text
AgroSense_Project/
├── .env.example              # Template for local environment variables
├── .gitignore                # Production grade Git exclusions
├── apphosting.yaml           # Firebase App Hosting configuration
├── firestore.rules           # Security rules for Firestore collections
├── next.config.ts            # Next.js compiler & build configurations
├── package.json              # Dependencies and compilation scripts
├── tailwind.config.ts        # Tailwind theme parameters & colors
├── tsconfig.json             # TypeScript compiler settings
└── src/
    ├── ai/                   # AI logic and Genkit definitions
    │   ├── flows/            # Custom AI pipeline flows (AI Farmer, Crop Rec, etc.)
    │   ├── ml_models/        # Local model labels and metadata
    │   └── genkit.ts         # Genkit engine and plugin initializer
    ├── app/                  # Next.js App Router Pages
    │   ├── dashboard/        # Dashboard layout, subroutes, and modules
    │   ├── signup/           # User registration page
    │   ├── layout.tsx        # Base root layout wrapper
    │   └── page.tsx          # Login & Guest exploration gateway page
    ├── components/           # Reusable UI React components
    │   ├── ui/               # Radix-based shadcn components
    │   ├── site-header.tsx   # Top navigation controls
    │   └── language-selector.tsx # Multi-lingual switcher
    ├── firebase/             # Firebase SDK client setup & services
    │   ├── auth/             # Authentications services (Email / Guest login)
    │   └── firestore/        # Firestore queries, database mutations
    └── lib/                  # Application utility functions & shared state
        ├── locales/          # Translation dictionaries (EN, HI, TE, TA, KN, ML, MR)
        ├── store.ts          # Zustand global state container
        └── translation.tsx   # React localization hook providers
```

---

## 🚀 Getting Started (Local Development)

Follow these simple steps to spin up the application on your local machine:

### 1. Prerequisites
Ensure you have the following installed:
*   [Node.js](https://nodejs.org/) (v18.x or newer recommended)
*   An [API Key from Google AI Studio](https://aistudio.google.com/) (free tier Gemini API)
*   An [API Key from OpenWeatherMap](https://openweathermap.org/) (for weather dashboard)

### 2. Clone the Repository
```bash
git clone https://github.com/YOUR_USERNAME/AgroSense.git
cd AgroSense
```

### 3. Configure Environment Variables
Create a `.env` file in the root directory by copying the template:
```bash
cp .env.example .env
```
Open `.env` and paste your active credentials:
```env
GEMINI_API_KEY=AIzaSy...YourActiveGeminiKey
WEATHER_API_KEY=e0342...YourActiveOpenWeatherKey
```

> [!WARNING]
> Never commit your active `.env` file to GitHub! The project is already configured with an optimized `.gitignore` to keep your credentials safe.

### 4. Install Dependencies
```bash
npm install
```

### 5. Run the Local Development Server
```bash
npm run dev
```
The server will boot up using Turbopack on port `9002`. Open your browser and navigate to:
👉 **[http://localhost:9002](http://localhost:9002)**

---

## 🧪 Testing & Verification

Keep your code clean, type-safe, and ready for deployment with the following utility commands:

*   **Type Checker:** Verify TypeScript types on the fly:
    ```bash
    npm run typecheck
    ```
*   **Linter Check:** Run ESLint rules to identify syntax or stylistic warnings:
    ```bash
    npm run lint
    ```
*   **Production Build:** Compile a static-optimized production bundle:
    ```bash
    npm run build
    ```

---

## 🌐 Production Deployment

The project is structured to deploy smoothly using **Firebase App Hosting** or traditional hosting strategies:

### Firebase App Hosting:
This repository includes an [apphosting.yaml](file:///e:/AgroSense_Project/apphosting.yaml) file, which automates building and scaling Next.js SSR apps in Firebase.
To deploy, connect your GitHub repository directly to Firebase App Hosting through the Firebase Console, and it will auto-deploy on every push to your main branch.

---

## 🛡️ License & Contributing

Contributions are welcome! Please open an issue or submit a pull request if you want to add new language support, expand the soil analytics models, or design better agricultural visualization boards.

Distributed under the MIT License. See `LICENSE` for more information.

---

<p align="center">
  Made with ❤️ for farmers worldwide. Let's make agriculture smart! 🌱
</p>

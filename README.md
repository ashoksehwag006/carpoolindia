# CarPoolIndia

CarPoolIndia is a carpool / ride-sharing app focused on the **Hyderabad–Bangalore corridor**, helping commuters and inter-city travelers share rides, split costs, and travel safely.

## Tech Stack

- **Frontend:** React (Vite)
- **Mobile:** Capacitor (Android platform), packaged as a native Android app
- **Backend (planned):** Node.js + Express
- **Data / Auth (planned):** Firebase

## Project Structure

```
src/
  screens/      # Top-level app screens (Search, Publish Trip, Trip Details, Profile, etc.)
  components/   # Reusable UI components
  services/     # Firebase and API integration
  locales/      # i18n resources (reserved for future use)
android/        # Native Android platform (Capacitor)
```

## Getting Started

```bash
npm install
npm run dev
```

## Building for Android

```bash
npm run build
npx cap sync android
npx cap open android
```

## App Identity

- **App name:** CarPoolIndia
- **Package ID:** com.ashokkumar.carpoolindia

## Status

Early scaffold — screens, components, and backend integration are not yet implemented.

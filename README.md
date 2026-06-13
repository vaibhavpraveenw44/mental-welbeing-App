# MindMitra - Mental Wellness Tracker

MindMitra is a mobile-first web app designed for Indian students preparing for high-stakes exams (like NEET, JEE, UPSC, etc.) to monitor and improve their mental well-being. Built for a Google Hackathon.

## Features
- **Onboarding & Profile:** Customizes the experience based on your specific exam and pressures.
- **Daily Check-ins:** Log mood, stress, energy, sleep, and write an open-ended journal entry.
- **AI Insights:** Uses Google's Gemini AI to analyze journal entries, identify hidden triggers, detect emotional patterns, and generate a personalized coping plan.
- **AI Companion Chat:** A warm, empathetic mentor to talk to when feeling overwhelmed.
- **Mindfulness Tools:** Quick, practical exercises designed for students (e.g., reset before a mock test).
- **Crisis Support:** Automatically detects high-risk language (self-harm, severe distress) and displays a crisis support card with emergency contact numbers (like 112).

## Tech Stack
- **Framework:** Next.js 15 (App Router)
- **Language:** TypeScript
- **Styling:** Tailwind CSS (v4)
- **AI Provider:** Google Gemini API (`@google/genai`)
- **Storage:** `localStorage` (structured in `lib/storage.ts` for easy Firestore migration later)

## How to Run

1. **Install Dependencies:**
   ```bash
   npm install
   ```

2. **Environment Variables:**
   Create a `.env.local` file in the root of the project:
   ```env
   GEMINI_API_KEY=your_gemini_api_key_here
   ```
   *Note: If no API key is provided, the app will gracefully fall back to mock AI responses so the demo can still be shown.*

3. **Run Development Server:**
   ```bash
   npm run dev
   ```
   Open [http://localhost:3000](http://localhost:3000) in your browser. Use the mobile view in your browser's dev tools for the best experience.

## Demo Script

1. **Start the App:** Open the app and you will be redirected to the `/onboarding` screen.
2. **Load Demo Persona:** Click the "Load Demo" button in the top right to instantly fill in details for "Aarav", a JEE aspirant. Click "Start Check-in".
3. **Daily Check-in:** 
   - Click "Sample Data" in the top right to inject a realistic, high-stress journal entry about a bad mock test.
   - Click "Analyze My Day".
4. **Insights Dashboard:** Observe the AI's analysis, including the Wellness Score, Hidden Triggers, Emotional Patterns, and Coping Plan.
5. **AI Chat:** Click the "Chat Mentor" button and type a worry (e.g., "I feel like I'm falling behind."). Observe the supportive response.
6. **Mindfulness:** Navigate to the Mindfulness tab to view the quick reset exercises.

## Why This Matters

Standard habit trackers fail students because they don't understand the nuance of exam pressure. MindMitra is different because it:
- **Understands journal context**: It reads between the lines of a rant about a mock test.
- **Finds hidden triggers**: It identifies that "comparing to friends" is the root cause of the day's stress, not just the syllabus.
- **Gives personalized coping support**: Instead of generic advice, it gives a 3-minute action plan specifically tailored to their current emotional state.
- **Handles crisis safely**: It immediately detects signs of severe distress and pivots from study advice to emergency support.

## Tested Edge Cases

We have rigorously tested MindMitra across various states to ensure reliability during the hackathon:
- **Empty journal:** Prompts the user to write more before analyzing to save API calls.
- **Normal journal:** Successfully parses light stress and provides gentle encouragement.
- **High stress / Low sleep:** Visually highlights extreme slider values with warnings on the check-in screen before submission.
- **First log vs. Multiple logs:** Emotional patterns gracefully display an "I need more logs" message until 3 entries are submitted.
- **AI failure fallback:** Automatically catches network/Gemini errors (or missing API keys) and safely injects a structured mock response so the UI never breaks.
- **Crisis text:** Immediately intercepts keywords (e.g. "hurt myself") before sending to Gemini, rendering a red Safety Card and suggesting 112.
- **Mobile responsive layout:** Bottom navigation, touch-friendly sliders, and appropriately sized touch targets for small screens.

## Privacy Note
For this prototype, all user entries are stored locally on the device via `localStorage`. MindMitra is not a medical or therapy service.

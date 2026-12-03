# AUREL — Enchanted Mirror Starter (v0.1)

A responsive, Samsung-friendly Progressive Web App prototype for the AUREL project.

## What is included

- Rose-gold, champagne, pearl, and pastel-lavender mirror interface.
- Original CSS-drawn mask avatar (not a Disney asset).
- Overview, Calendar, Mail, Tasks, Memory, and Settings panels.
- Local demo chat responses.
- Add/complete/delete tasks.
- Add/delete explicitly saved memory notes.
- Browser speech-synthesis voice preview using an `en-GB` voice when the device provides one.
- PWA manifest and service worker.

## Important prototype boundaries

This is a front-end prototype. It does **not** connect to Gemini, OpenAI, Claude, Google Calendar, Gmail, browser search history, phone calls, or a real AI memory service. Calendar and Mail content is fictional sample data. Tasks, chat history, and notes are stored in this browser's local storage and are not synchronized between devices. Do not enter sensitive information.

The voice preview uses the voices installed on the device/browser. It requests English (United Kingdom), but cannot guarantee a particular accent or voice. Speech recognition and continuous background listening are not implemented.

## Run locally

You need Node.js 20 or later.

```bash
npm install
npm run dev
```

Open the local URL printed by Vite. To create a production build:

```bash
npm run build
npm run preview
```

For PWA installation, serve the app over HTTPS (or localhost). On a Samsung tablet, open the deployed HTTPS address in Chrome or Samsung Internet, open the browser menu, and choose **Add to Home screen** or **Install app** if offered. Exact wording varies by browser version.

## Suggested next development stages

1. Add a backend (for example, a small Node/TypeScript service) and user authentication.
2. Add a server-side provider adapter for one AI API first. Store API keys only in server environment variables; never place secrets in browser code.
3. Add a provider-neutral model router for Gemini, OpenAI, and Anthropic.
4. Add a database-backed memory service with user review, export, correction, and deletion controls.
5. Add Google OAuth and narrowly scoped Calendar/Gmail API access. Request only the permissions needed and show an approval step before sending mail or changing events.
6. Explore Android-native widgets and call integrations separately; a PWA cannot freely control the Android lock screen or answer cellular calls.

## Suggested provider adapter contract

A future backend can implement a common interface such as:

```ts
export type AurelMessage = {
  role: "system" | "user" | "assistant";
  content: string;
};

export interface ModelProvider {
  id: "gemini" | "openai" | "anthropic";
  respond(input: {
    messages: AurelMessage[];
    tools?: unknown[];
  }): Promise<{ text: string }>;
}
```

Each provider adapter should translate this internal contract into that provider's official API format. Do not expose provider API keys to the frontend.

## Data and privacy

The prototype uses browser `localStorage`. Anyone with access to the same browser profile may be able to access its local data. The Settings panel includes a control to clear demo data. This is not a secure multi-user memory vault.

# TalentSleuth AI

A Next.js and TypeScript application for reviewing resumes alongside public GitHub activity. The server extracts resume text, looks for a GitHub profile and uses Gemini to generate an assessment for human review.

## Local setup

1. Install Node.js 22 and run `npm ci --legacy-peer-deps`.
2. Create a Firebase web app, enable email/password and Google sign-in, and configure Firestore with access limited to the signed-in user's records.
3. Copy `.env.example` to `.env.local`. Fill in the Firebase web configuration and add a server-side Gemini API key. Restart the dev server after changing these values.
4. Run `npm run dev` and open http://localhost:3000. Register, sign in and upload a synthetic resume.

## Data handling

Firebase web settings are visible in the browser. Keep the Gemini key server-side. Use fictional resumes for demos because analysis may send resume content to external services. Verify generated claims against the original resume and repositories before drawing conclusions.

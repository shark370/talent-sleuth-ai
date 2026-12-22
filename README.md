# TalentSleuth AI

A Next.js and TypeScript application for reviewing resumes alongside public GitHub activity. The server extracts resume text, looks for a GitHub profile and uses Gemini to generate an assessment for human review.

![Next.js](https://img.shields.io/badge/Next.js-143453?style=flat-square) ![TypeScript](https://img.shields.io/badge/TypeScript-006D77?style=flat-square) ![Firebase](https://img.shields.io/badge/Firebase-3155A6?style=flat-square) ![Gemini](https://img.shields.io/badge/Gemini-534783?style=flat-square)

## Interface preview

A tour of the landing page and feature guide. The recording does not submit a résumé or run an assessment.

[View the short walkthrough (MP4)](demo.mp4) · [Open the second view](detail.png)

![TalentSleuth AI screenshot](preview.png)

## Local setup

1. Install Node.js 22 and run `npm ci --legacy-peer-deps`.
2. Create a Firebase web app, enable email/password and Google sign-in, and configure Firestore with access limited to the signed-in user's records.
3. Copy `.env.example` to `.env.local`. Fill in the Firebase web configuration and add a server-side Gemini API key. Restart the dev server after changing these values.
4. Run `npm run dev` and open http://localhost:3000. Register, sign in and upload a synthetic resume.

## Data handling

Firebase web settings are visible in the browser. Keep the Gemini key server-side. Use fictional resumes for demos because analysis may send resume content to external services. Verify generated claims against the original resume and repositories before drawing conclusions.

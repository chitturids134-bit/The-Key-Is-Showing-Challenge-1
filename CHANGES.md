# The Key Is Showing - Security Fix

## The Problem

**File:** `src/App.jsx`, lines 9 and 23

The OpenAI API key was passed directly in the Authorization header from a frontend fetch call. The key was stored as `import.meta.env.VITE_OPENAI_API_KEY` and used in line 23:

```javascript
'Authorization': `Bearer ${apiKey}`,
```

**Why this is a security risk:**

A VITE_ prefixed environment variable is bundled into the frontend JavaScript during the build process. This means the API key is visible in plain text in the browser's DevTools Network tab for anyone who inspects the request. Additionally, bots actively scan GitHub repositories for API key patterns and can find exposed keys within minutes of a push, leading to automated billing attacks against the account holder.

**Screenshot:** [before-devtools.png] - Authorization header with Bearer sk- key visible in browser Network tab

## What Was Changed

1. Created `backend/services/aiService.js` - Moved all LLM interaction to a dedicated backend service that reads the API key from `process.env.OPENAI_API_KEY` (server-side environment variable only)

2. Added POST `/api/summarize` route in `backend/index.js` - Created a backend endpoint that receives notes from the frontend, calls the AI service, and returns the summary

3. Updated `src/App.jsx` - Replaced the direct OpenAI fetch call with `fetch('/api/summarize')`. Removed all OpenAI references from the frontend code

4. Created `backend/.env.example` - Added documentation for required environment variables without exposing actual values

## Why This Matters

A publicly exposed API key is not just a security risk - it is a billing risk. Anyone who finds the key can generate charges against the account holder's credit card with no recourse. Bots actively scan GitHub commits for key patterns within minutes of a push. In 2023, a developer exposed an OpenAI key in a frontend app and incurred $47,000 in charges within 48 hours.

## After

**Screenshot:** [after-devtools.png] - Authorization header absent from all browser network traffic. No requests to api.openai.com, only requests to the backend `/api/summarize` endpoint.

**Grep verification:**
```bash
grep -rn "openai\|OPENAI\|api\.openai\|Bearer sk-" src/
```
Result: Zero references in frontend code

**Architectural shift:**
- Before: Frontend → OpenAI API (key exposed in browser)
- After: Frontend → Backend → OpenAI API (key secure on server)

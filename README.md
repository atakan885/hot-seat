# Hot Seat

A single-page English interview-practice app with 64 general interview questions, a no-repeat question reel, timers, browser speech recognition and synthesis, job-specific preparation, AI feedback and browser-local history. No account or database.

## Run the standalone app
Open `public/index.html` in a recent browser (or serve it with a static HTTP server). General practice works without AI. Chrome or Edge on HTTPS/localhost is recommended for speech recognition. When AI is not available, related controls are hidden. The standalone file is also suitable for a static GitHub Pages site, but AI will not be available there.

## Run the full app locally
Requires Node.js 20.9+. Run `npm install`, copy `.env.example` to `.env.local`, set `ANTHROPIC_API_KEY` and a long random `HOTSEAT_ACCESS_CODE`, then `npm run dev`. Open http://localhost:3000. The optional `ANTHROPIC_MODEL` overrides the current default `claude-sonnet-5-5`. The access code is entered into the app when requesting AI, not stored in localStorage. Never expose the API key to the browser or commit it to GitHub. Enable web search in your Anthropic account if required. API and search usage may incur fees; set a provider spending limit. The lightweight request throttle is per server instance, not a distributed quota.

## Deploy (e.g. Vercel)
1. Create a separate `hot-seat` GitHub repository and upload the full project tree (not the ZIP itself). Do not upload `.env.local`.
2. Import the repository into Vercel as a Next.js project.
3. Set `ANTHROPIC_API_KEY` and `HOTSEAT_ACCESS_CODE` in the hosting dashboard's environment variables. Optionally set `ANTHROPIC_MODEL`.
4. Deploy. The public practice UI remains accessible without an account. Only users with the access code can make paid AI requests.
5. Test posting analysis, feedback and web search with your own API credentials.

## Data and privacy
The app saves learning state and extracted document text to `hotseat.v1.state` in browser localStorage. No backend database. Anthropic receives selected text only on AI requests. The web search feature sends only company, role and topic information. Speech recognition can send audio to the browser vendor's recognition service. File extraction runs locally (PDF.js and Mammoth are loaded from cdnjs when needed). Clear site data to remove all browser-stored information. AI output is escaped; only HTTPS links are rendered. Do not upload sensitive personal data to shared devices.

## Notes
A separate server is needed for Anthropic calls; a personal Claude subscription does not provide API usage for this external app. AI results depend on the configured model and account permissions. Timers, speech and file extraction depend on browser capability. This is a working MVP, not a production security audit.

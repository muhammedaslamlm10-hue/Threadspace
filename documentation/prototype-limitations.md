# Prototype Limitations

*Project: Threadspace · Creator: Muhammed Aslam S.*

Threadspace is an experimental frontend prototype designed to demonstrate interaction ideas and user workflows. It is not a production AI service, a new AI model, or a replacement for existing conversational AI platforms.

## What Works Locally Today
- Single-file static HTML/CSS/JavaScript execution with zero build step (compatible with static hosting such as GitHub Pages).
- All interactive UI flows: branching and tree navigation, 3-state timeline markers and independent scrolling, Saved Messages indexing and jump navigation, collapsible Response Outlines, selective import-link creation/decoding, and responsive desktop and mobile layouts.

## Simulated Functionality & Technical Boundaries

1. **No Live AI Model or API Integration**
   - Assistant responses (`generateSimulatedResponse`) are template-based simulations running locally in the browser.
   - The top-left model selector (`Threadspace 4`, `Threadspace 4 Reasoning`, `Threadspace Mini`) updates UI state only and does not route requests to different models or external APIs.

2. **Browser-Only Persistence (`localStorage`)**
   - Created branches, bookmarks, custom tags, new chats, and revoked link IDs are stored under `threadspace_workspace_v4` in the user's browser `localStorage`.
   - Data does not sync across devices or browsers, and clearing browser storage resets the workspace to its default sample conversations.

3. **Local URL-Encoded Selective Import Links**
   - Selective import links serialize chosen messages directly into the `#import=<id>.<base64url>` fragment of the URL so the workflow can be tested without a server.
   - Because there is no backend database, link revocation is enforced locally within the same browser's `localStorage` rather than centrally across different users or devices.
   - Very large selections produce long URLs because the snapshot is carried inside the URL hash.

4. **No User Accounts or Authentication**
   - The `"Alex Rivera"` profile shown in the sidebar footer is a fictional demo placeholder inside the prototype UI (retained only for demonstration); the project was created by **Muhammed Aslam S.** There is no sign-in, permissions system, or multi-user workspace backend.

5. **External CDN Dependencies**
   - Styling and typography rely on Tailwind CSS Play CDN (`cdn.tailwindcss.com/3.4.17`) and Google Fonts (`Inter` and `JetBrains Mono`), so an internet connection is required when loading the page uncached.

## What Production Implementation Would Require
Turning these interaction patterns into a production system would require:
- A backend database (storing message trees, branch pointers, tags, and bookmarks per user).
- Server-side shareable snapshot storage with token-based access control and real revocation.
- Integration with an actual LLM inference API and streaming response pipeline.
- Authentication and cross-device state synchronization.

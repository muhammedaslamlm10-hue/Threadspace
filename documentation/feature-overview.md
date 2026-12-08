# Feature Overview

*Project: Threadspace · Creator: Muhammed Aslam S.*

This document describes the features implemented in `index.html` and distinguishes between working frontend UI interactions and simulated prototype behaviors.

## Workspace Layout
Threadspace uses a familiar conversational layout organized into three main areas:
1. **Left navigation panel (`#sidebar`)**: Searchable conversation history with expandable branch trees, **Saved messages**, **Open import link**, and workspace settings (including light/dark theme toggle).
2. **Central conversation area (`#chatScrollArea`)**: Message thread with markdown/code rendering, inline fork switchers (`< 1 / N >`), per-message action bars, and bottom message composer.
3. **Right-side conversation timeline (`#timelineRail`)**: Compact vertically scrollable marker rail available on both desktop and mobile.

---

## 1. Conversation Branching
- **Working frontend behavior:**
  - Clicking **Branch from here** on any user or assistant message opens a dialog preserving conversation history up to that message.
  - Creating a branch automatically expands the parent conversation's hierarchy in the left sidebar so **Primary Chat** and its branches remain grouped together.
  - Users can switch branches via the sidebar tree, the desktop header branch dropdown, the inline fork switcher at the branching message, or the mobile branch bar.
- **Simulated behavior:**
  - If an initial prompt is included when creating a branch (or sent in the composer), the reply is generated locally by a JavaScript template function rather than a live AI model.

## 2. Conversation Timeline
- **Working frontend behavior:**
  - The pre-loaded *TelemetryPulse Platform Build* conversation contains 26 user-assistant exchanges (52 messages), each represented as a marker dot on the right timeline.
  - **Blue marker:** Ordinary conversation point.
  - **Green marker:** Marked **Important** via the message action bar or options menu; unmarking restores the previous state.
  - **Yellow marker:** Assigned one or more custom tags (such as `Project Idea`, `Technical Reference`, `Important Explanation`, or `To Implement Later`) via the tag modal; tags can be added, renamed, or removed, and removing all tags restores the marker to green (if important) or blue.
  - **Current-position indicator:** A transparent circular outline surrounds whichever marker corresponds to the current scroll or selected position without changing its underlying color.
  - **Independent scrolling & expanded list:** The dot viewport (`#timelineDotViewport`) scrolls independently via mouse wheel, touch/pointer drag, or chevron buttons without moving the main conversation. Expanding the timeline reveals `All`, `Important`, and `Tagged` filters alongside the 4-item legend.

## 3. Saved Messages
- **Working frontend behavior:**
  - Messages marked **Important** (green) or assigned a custom tag (yellow) appear in the **Saved Messages** slide-over panel (`#savedPanel`).
  - Users can search saved entries, toggle between **All chats** and **Current chat**, filter by **Important** or tag pills, and click **Jump →** to switch directly to the originating conversation, branch, and scroll position.
  - *Implementation note:* There is no separate uncolored "Save" toggle independent of **Important** and **Tag**; both actions populate **Saved Messages**.

## 4. Subtopic Navigation
- **Working frontend behavior:**
  - Multi-heading assistant responses (`>= 2` `##` or `###` headings) automatically display a collapsible **Response outline** card at the top of the message.
  - Selecting any section heading jumps smoothly to that anchor inside the response and highlights it.

## 5. Selective Conversation Sharing & Importing
- **Working frontend behavior:**
  - The header **Share** button opens a unified dialog offering two paths:
    1. **Share entire conversation:** Copies the full text transcript to the clipboard.
    2. **Create selective import link:** Opens the turn-selection builder where users can choose all or non-consecutive turns, switch any turn between `User + Assistant` and `Assistant only`, preview selected items in chronological order, generate a URL-encoded import link, copy it, or revoke it locally.
  - **Recipient workflow (`Open import link`):** Recipients paste a generated link into **Open import link** in the left navigation panel, review shared messages in chronological order, optionally uncheck items, and either **Continue in a New Chat** or **Import into Existing Conversation** (as a new branch or appended messages with a confirmation step).
- **Simulated / local-only behavior:**
  - Links encode the selected snapshot locally in the `#import=...` URL hash, and link revocation and workspace changes persist in browser `localStorage` rather than a backend server.

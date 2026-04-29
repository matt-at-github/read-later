# read-later: PRD

## Problem Statement

Users accumulate links throughout their day from multiple sources (web, social media, messaging apps) but have no unified, lightweight way to capture and organize them for later consumption. Existing solutions (Pocket, Instapaper, Raindrop) are feature-heavy and require accounts. There's demand for a personal, mobile-native, offline-first link collection tool that integrates seamlessly with native share sheets and works without mandatory sign-up.

## Solution

**read-later** is a mobile-first PWA that lets users capture links directly from their phone's share sheet, organize them with flat tags, search full-text, and mark as read. It's offline-first (IndexedDB), syncs to a backend (Convex) when authenticated, and works without an account. Built with React, shadcn/ui dark-first design, and installable as a PWA.

Core flow: User shares link → PWA receives via Web Share Target API → Modal to pick tags + optional note → Link persists locally → Syncs to Convex if authed → Browse, search, read, mark done.

## User Stories

1. As a mobile user, I want to share any link directly to read-later from my phone's native share sheet, so that I can quickly capture links without leaving my current app.

2. As a mobile user, I want the share flow to be fast (quick-add modal), so that I don't lose focus on what I'm doing.

3. As a user, I want to organize links with tags (e.g., "Read", "Watch", "Research", "Products"), so that I can find them later.

4. As a user, I want to add multiple tags to a single link, so that I can categorize from different perspectives (e.g., "AI" + "Research" + "To-Read").

5. As a user, I want to rename, reorder, and delete tags, so that my tag system evolves with my needs.

6. As a pro user, I want custom colors for tags, so that I can visually distinguish categories at a glance.

7. As a user, I want to add optional notes to a link, so that I can remember why I saved it or add context.

8. As a user, I want the app to auto-fetch link titles from Open Graph tags (or `<title>` fallback), so that I don't have to type titles manually.

9. As a user, I want to manually edit link titles after saving, so that I can correct or clarify titles for my own reference.

10. As a user, I want to see all my links in a list view, so that I can browse my entire collection.

11. As a user, I want to search links by title, URL, or notes (full-text), so that I can quickly find what I'm looking for.

12. As a user, I want to filter links by tag, so that I can view only links in a specific category.

13. As a user, I want to sort links by date added or alphabetically, so that I can organize my view.

14. As a user, I want to mark links as read/unread, so that I can track which links I've already consumed.

15. As a user, I want to filter to show only unread links, so that I can focus on new items.

16. As a user, I want the app to work offline, so that I can view my links even without internet.

17. As a user, I want my offline data to sync to a backend when I'm online and authenticated, so that I can access my links from multiple devices.

18. As a user, I want to create an account using Google OAuth, so that I can authenticate without managing passwords.

19. As a user, I want optional email/password auth as a fallback, so that I have an alternative if OAuth is unavailable.

20. As a user, I want to use the app without an account, so that I can try it quickly without commitment.

21. As a free user, I want to save up to 1000 links, so that I have a reasonable quota before considering the pro tier.

22. As a free user at the 1000-link limit, I want a soft limit (warning at 950), so that I'm nudged to upgrade without being blocked.

23. As a pro user, I want unlimited link storage, so that I can save as many links as I want.

24. As a pro user, I want cross-device sync via Convex, so that I can access my links on any device.

25. As a pro user, I want custom tag colors, so that my collection is more visually organized.

26. As a user, I want the app to install as a PWA on my phone, so that it appears in my app drawer and can be launched like a native app.

27. As a user, I want the app to cache correctly and update service workers, so that updates roll out without user intervention.

28. As a mobile user, I want a responsive, touch-optimized UI, so that the app is fast and easy to use on small screens.

29. As a desktop user, I want the app to work on desktop browsers too, so that I can manage links on a larger screen.

30. As a user, I want dark mode (default), so that the app is easy on the eyes.

31. As a pro user, I want the option to switch to light mode, so that I have a choice of themes.

32. As a user, I want link metadata (URL, title, optional OG description) to display, so that I have context before clicking.

33. As a user, I want the Inbox tag as a default landing spot for shared links, so that I can triage them later.

34. As a user, I want to rename or delete the Inbox tag, so that I can customize my workflow.

35. As a user, I want to set a custom default category in settings instead of Inbox, so that shared links go directly to my preferred location.

36. As a user, I want to drag-and-drop reorder tags, so that I can organize my categories intuitively.

37. As a user, I want to delete a tag and have the UI prompt me to reassign links, so that I don't lose data.

38. As a user, I want to rename a tag and have all links automatically update, so that I don't need to manually re-tag.

39. As a user, I want to export my links as JSON or HTML, so that I have a backup or can migrate to another service.

40. As a user, I want to import links from a JSON file, so that I can restore from backup or migrate from another app.

41. As a future feature, I want to import from Pocket or Instapaper, so that I can migrate existing collections.

42. As a user, I want minimal analytics (user count, links added per day, no PII), so that I can understand app usage without privacy concerns.

43. As a user, I want no third-party trackers, so that my data stays private.

44. As a user, I want the app to load in under 2 seconds, so that it feels responsive.

45. As a user, I want to handle 10k+ links without lag, so that the app scales to my collection size.

## Implementation Decisions

### Modules & Architecture

- **LinkManager** — Core module for CRUD operations on links (add, update, delete, mark read/unread). Exposes simple interface: `addLink(url, tags, note)`, `updateLink(id, ...)`, `getLinks()`, `toggleRead(id)`. Storage-agnostic (uses StorageLayer).

- **TagManager** — Handles tag operations (create, rename, delete, reorder, custom colors for pro). Enforces tag constraints and updates all affected links on rename/delete.

- **MetadataFetcher** — Fetches link metadata (OG tags → `<title>` → domain). Runs client-side with optional server-side caching. Fallback: user can edit title manually.

- **StorageLayer (IndexedDB Adapter)** — Abstracts local persistence using IndexedDB. Exposes schema for links and tags. Handles migrations and integrity checks. No server calls from this layer.

- **CloudSync (Convex Integration)** — Syncs local IndexedDB state to Convex backend bidirectionally. Handles conflict resolution (last-write-wins for now). Requires authentication. Only runs if user is logged in.

- **WebShareTarget** — Registers PWA as a share target. Handles incoming share intents from native Android/iOS share sheet. Routes to quick-add modal.

- **SearchFilter** — Full-text search across link titles, URLs, and notes. Filtering by tag(s). Sorting by date or alphabetically. Operates on in-memory index from IndexedDB.

- **AuthManager** — Google OAuth via Convex. Email/password fallback. Manages auth tokens and user state.

- **UI Components** — React + shadcn/ui dark-first. Mobile-first responsive. Components: LinkList, LinkCard, TagPicker, SearchBar, SettingsPanel, QuickAddModal, etc.

- **PWA & ServiceWorker** — Manifest.json, installable on mobile. ServiceWorker caches app shell and static assets. Skips cache on dynamic content (links, tags). Auto-updates when new version deployed.

- **Convex Backend** — Database schema for users, links, tags, sync state. Queries for auth, link CRUD, tag management. Handles user-specific data filtering and validation.

### Technical Clarifications

- **Offline-first:** All data lives in IndexedDB first. Sync to Convex is a background operation after writes succeed locally.

- **Conflict resolution:** Last-write-wins on tags/links. Timestamps are used to determine resolution. No manual conflict UI in MVP.

- **Web Share Target API:** Android/iOS only. Desktop share is out of scope for MVP.

- **Free vs. Pro:** Enforced on backend (Convex). Pro unlocks: unlimited storage, cross-device sync, custom tag colors, light mode option.

- **Soft limit enforcement:** Frontend warns at 950 links, continues allowing adds up to backend limit (enforced server-side at 1000 for free tier).

- **Authentication:** Google OAuth preferred (simplicity). Email/password as secondary auth method.

- **Convex over Firebase:** Convex chosen for simpler schema management, better sync semantics, and TypeScript-first development.

### Schema (IndexedDB + Convex)

**IndexedDB Tables:**
- `links` — `{ id, url, title, note, tags[], readStatus, createdAt, updatedAt, syncId }`
- `tags` — `{ id, name, color?, order, createdAt, updatedAt, syncId }`
- `syncState` — `{ key, lastSync, pendingChanges[] }`

**Convex Tables:**
- `users` — `{ _id, email, authProvider, plan (free|pro), createdAt }`
- `links` — `{ _id, userId, url, title, note, tags[], readStatus, createdAt, updatedAt }`
- `tags` — `{ _id, userId, name, color?, order, createdAt, updatedAt }`

### API Contracts

**Convex Queries:**
- `getUser()` — returns authenticated user or null
- `getLinks(filter?, sort?)` — returns paginated links for user
- `getTags()` — returns all tags for user

**Convex Mutations:**
- `addLink(url, title, note, tags[])` — creates link, returns ID
- `updateLink(id, ...)` — updates link fields
- `deleteLink(id)` — soft or hard delete
- `toggleRead(id)` — flip read status
- `addTag(name)` — creates tag
- `renameTag(id, newName)` — renames tag and updates all links
- `deleteTag(id)` — deletes tag, accepts retagging input for affected links
- `reorderTags(tagIds[])` — updates tag order

### UI/UX Notes

- Quick-add modal on share: URL auto-filled, tag dropdown, note textarea. Submit saves to IndexedDB immediately.
- List view: cards show title, URL domain, tags, read status. Swipe or menu to delete.
- Search/filter: tap search icon, full-text input, tag filter chips. Real-time filtering.
- Settings: auth status, toggle light/dark mode (pro), export/import, app version.

## Testing Decisions

Tests verify external behavior, not internal implementation details.

**What makes a good test:**
- Tests user-facing outcomes (data saved, retrieved, filtered correctly)
- Does not mock internal methods; tests through public interfaces
- Deterministic and isolated (no external API calls; use test fixtures)

**Modules to test:**
- **LinkManager** — add link with tags, update, delete, mark read/unread, retrieve
- **TagManager** — create/rename/delete tags, reorder, color assignment
- **SearchFilter** — full-text search, tag filtering, sorting
- **StorageLayer** — IndexedDB persistence, migrations, data integrity

**Test setup:**
- Use Jest + React Testing Library for unit/integration tests
- Mock Convex client (no server dependency)
- Mock MetadataFetcher (avoid real HTTP)
- Use in-memory IndexedDB emulation or better-sqlite3 for StorageLayer tests

**Prior art:** 
- Similar to link-saving apps (Pocket, Raindrop): test data structures, filtering logic, sync state
- Prior projects in repo (auto-invoice, t3code) use Jest + Vitest; follow same patterns

## Out of Scope

- Collaborative sharing of collections (public/private read-only sharing) — future feature
- Integration with Pocket, Instapaper imports — future feature, requires API keys
- Full-page content capture (body text scraping) — MVP stores URL + metadata only
- Custom hexadecimal tag colors — predefined palette only for MVP
- Advanced conflict resolution UI — last-write-wins sufficient for MVP
- Analytics beyond basic event tracking (no user behavior profiling)
- Desktop-native apps (Electron, native iOS/Android) — PWA only for MVP
- Real-time collaboration — single-user per account for MVP
- AI-powered categorization — future feature

## Further Notes

- **Launch MVP:** 6-8 weeks. Core: add, tag, search, read/unread, offline, auth, Convex sync.
- **Performance target:** <2s load, handle 10k+ links.
- **Mobile first:** Optimize for touch, test on iOS Safari and Android Chrome.
- **PWA installability:** Manifest, ServiceWorker, HTTPS required.
- **Public repo:** No secrets in code; Convex API keys stored as env vars.
- **Extensibility:** Module boundaries designed to support future features (sharing, AI tagging, imports) without major refactors.

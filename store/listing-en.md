# Chrome Web Store Listing — English

## Product name

BookmarkFlow Bar

## Short description

Turn Chrome bookmarks into a multi-row bar, searchable command palette, mobile sync bridge, and organized new-tab workspace.

## Detailed description

Your bookmarks already contain the tools, references, and destinations you use every day. BookmarkFlow Bar makes them faster to reach without moving them into another service.

Add a customizable multi-row bookmark bar to ordinary web pages, search your entire bookmark library from the keyboard, sync seamlessly with your phone's Mobile Bookmarks folder, pin important folders to a side rail, and enjoy a calm, focused new-tab workspace.

HIGHLIGHTS

• Phone-to-PC Mobile Bookmarks Bridge: Two-way instant access to bookmarks saved on your mobile browser via the "📱 Mobile" folder rail and quick-save chip
• Instant "📱 Mobile" search tab in both the Spotlight Command Palette (Alt + Shift + K) and New Tab search bar
• Folder menu visit-count badges (14×, 🔥) that highlight your most-used links at a glance
• Dynamic folder sorting (A-Z, Newest, Most Visited) with persistent memory and one-click reset (Shift+Click or Right-Click)
• Seamless fullscreen focus that automatically hides the bar during fullscreen video or gaming and restores your layout on exit
• Adaptive New Tab bottom spacing that stays clear of browser customize bars in Chrome and Brave
• Smart filter tabs (All, Folders, Tags, Reading List, Mobile) with smooth arrow-key navigation
• Modern folder menu header with one-click "+ Bookmark/Folder" and "↗ Open All" actions
• Instant in-folder search with live character highlights and quick clear (×) button
• Middle-click background tab opening and right-click incognito window actions
• 5 curated dark themes (Gold Obsidian, OLED Black, Emerald Matrix, Cyber Indigo, Turquoise Glow)
• Direct search link capture and one-click folder chips to save links without leaving search
• Instant smart search badges that recognize web links, commands, tags, folders, and open tabs on your device
• Full bar hide/restore shortcut (Alt + Shift + H), subtle screen-edge restore handle, and toolbar status badge
• Universal undo (Ctrl + Z) with visual progress feedback and instant toast notifications
• High-contrast visual clarity and full keyboard navigation support across every menu and dialog
• Optional Windows Desktop Companion for global system shortcuts (Win + Shift + B)
• Stash all open tabs into a timestamped folder with a single click or keyboard command (#stash)
• Offline JSON backup and restore for bookmarks, settings, tags, and reading list
• Local smart auto-tagging (#tag) and instant tag filtering
• Built-in offline Reading List drawer right inside your New Tab page
• Built-in Bookmark Health and Dead Link Inspector to find duplicate or broken links locally
• Spotlight / Raycast style real-time search palette with cyclic arrow navigation
• Focused New Tab with digital clock, contextual greeting, Quick Shortcuts grid, and daily shortcut tips
• Multi-row bookmark bar with favicons, titles, compact density, and horizontal scrolling
• Optional left or right folder rail with device-local pinned folders and custom folder colors
• Context actions for opening, copying, renaming, adding, deleting, coloring, and drag-and-drop reordering
• Streamer mode for a clean, icon-focused presentation during screen sharing or recording
• Per-site visibility controls and optional automatic hiding on login, payment, and banking pages
• Built-in starter layout profiles and interactive setup tour
• Prominent first-run privacy choice before bookmark or page access begins
• No BookmarkFlow account, tracking, advertising, or external bookmark server

PRIVACY-FIRST BY DESIGN

BookmarkFlow works directly with the bookmark library already managed by Chrome. It never uploads your bookmarks, search queries, or browsing history to an external server. General display preferences can sync through your browser profile when enabled, while per-site visibility rules, pinned folder choices, visit counters, and folder colors stay on your device.

Only HTTP, HTTPS, and mailto bookmark links are rendered or opened. The in-page bar runs inside an isolated extension container so website styles and scripts do not interfere with your bookmarks.

HOW IT WORKS

After installation, follow the built-in setup tour, choose a starting layout, and optionally hide Chrome's default bookmark bar. Expand BookmarkFlow with the compact BF button, open the command palette with the search button or Alt + Shift + K, and customize keyboard shortcuts anytime at chrome://extensions/shortcuts.

IMPORTANT LIMITATIONS

Browsers do not allow extensions to display in-page bars on internal browser pages such as chrome:// settings or the Chrome Web Store itself. BookmarkFlow provides its own dedicated New Tab workspace page where all features remain available.

## Suggested category

Workflow & Planning

## Language

English

## Support URL

https://github.com/mcolaker/BookmarkFlow-Bar/issues

## Privacy policy URL

https://mcolaker.github.io/BookmarkFlow-Bar/privacy/

## Single purpose statement

BookmarkFlow Bar improves access to and organization of the user's existing Chrome bookmarks through a customizable in-page bar, searchable palette, folder rail, and new-tab workspace.

## Permission rationale

- `bookmarks`: Reads and manages the user's bookmark tree for display, search, folders, and user-initiated bookmark actions.
- `storage`: Saves layout, appearance, onboarding, visibility, and local folder, site, and visit-counter preferences.
- `favicon`: Displays Chrome-managed bookmark favicons without using an external icon service.
- `search`: Sends user-submitted new-tab web searches to the default search provider already selected in Chrome.
- `tabs`: Reads titles and URLs of open tabs only when the user explicitly triggers "Save all tabs to folder" (Stash Tabs), saving them locally into a bookmark folder.
- `scripting`: Injects the in-page bookmark bar into already-open HTTP/HTTPS tabs upon installation or when initial consent is granted, so users do not need to restart the browser or manually reload existing tabs.
- `<all_urls>`: Shows the optional bookmark interface on ordinary websites, with global and per-site visibility controls; Chrome-protected pages remain inaccessible.

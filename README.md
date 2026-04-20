# LeetCode Smart Tracker

A Chrome Extension (Manifest V3) to capture, organize, and track LeetCode problems with daily analytics, revision workflow, and folder-based problem management.

## Overview

LeetCode Smart Tracker helps students and interview candidates:

- Save current LeetCode problem directly from the problem page.
- Organize saved questions into custom folders (for example: Arrays, DP, Graph).
- Track daily solved progress from LeetCode activity.
- Compare today vs yesterday progress.
- View weekly trend and daily history.
- Measure "Daily New Solved" from profile total delta.

## Key Features

- Smart capture of title, difficulty, URL, and tags from LeetCode problem pages.
- Auto-detection of Accepted submissions via content script.
- Background sync and persistence using chrome.storage.local.
- Folder library with searchable problem list.
- Problem status workflow: Not Started, In Progress, Solved, Revision Needed.
- Daily analytics dashboard with multiple progress bars:
	- Today's solves from LeetCode
	- Library solved progress
	- Daily new solved (today profile total - previous day profile total)
- Duplicate protection:
	- Same problem is counted only once per day.
	- Same-day duplicate Accepted events are ignored.
	- Same problem can count again on a new day.

## Screens and Tabs

- Quick: Problem capture + daily consistency snapshot.
- Stats: Daily comparison, weekly metrics, and expandable history.
- Lib: Folder and problem management.
- Acc: Profile settings, target settings, and sync action.

## Tech Stack

- React 19
- Zustand (state management)
- Tailwind CSS 4
- Vite 7
- Manifest V3 APIs:
	- chrome.storage
	- chrome.tabs
	- chrome.scripting
	- content scripts + service worker

## Project Structure

```text
leetcode-smart-tracker/
	public/
		manifest.json
	src/
		background/
			background.js
		content/
			content.js
		popup/
			Popup.jsx
			Dashboard.jsx
			DailyStats.jsx
			FolderView.jsx
			ProfileView.jsx
			ProblemCard.jsx
		store/
			useProblemStore.js
		utils/
			leetcodeApi.js
			storage.js
			dailyStats.js
```

## Data Model (Stored in chrome.storage.local)

Storage key: `leetcode_tracker_data`

Main sections:

- folders: Array of folder objects with problems.
- stats:
	- streak
	- lastActiveDate
	- totalSolved
	- dailyTarget
	- leetcodeUsername
	- solvedTodayUrls
	- allTimeSolvedSlugs
	- profileTotalSolved
	- prevDayProfileTotalSolved
	- profileCountDate
- dailyHistory: Day-wise solved records and problem details.

## How Daily Tracking Works

1. The extension records accepted solves for the current day.
2. Same problem is deduplicated by slug for that day.
3. At day rollover, today's list resets while history remains saved.
4. Daily comparison uses dailyHistory (today vs yesterday).
5. Daily New Solved is computed as:

```text
dailyNewSolved = max(0, profileTotalSolved - prevDayProfileTotalSolved)
```

This gives an interview-focused view of how many truly new problems were solved today.

## Installation

### Prerequisites

- Node.js 18+
- npm
- Google Chrome

### Setup

```bash
npm install
npm run build
```

### Load Extension in Chrome

1. Open `chrome://extensions`.
2. Enable Developer mode.
3. Click Load unpacked.
4. Select the `dist` folder.

After any code changes:

```bash
npm run build
```

Then click Reload on the extension in `chrome://extensions`.

## Development Scripts

- `npm run dev` - Run Vite dev server (UI development).
- `npm run build` - Build extension into `dist`.
- `npm run preview` - Preview production build.
- `npm run lint` - Run ESLint.

## Usage Guide

1. Open any LeetCode problem page.
2. Open the extension popup.
3. Add current problem to a target folder.
4. Submit on LeetCode and get Accepted.
5. Open Profile tab and click Sync with LeetCode when needed.
6. Track progress in Quick and Stats tabs.

## Permissions Used

- `storage`: Save folders, stats, and history locally.
- `tabs` and `activeTab`: Detect current LeetCode problem tab.
- `scripting`: Inject content script into matching pages.
- `host_permissions` for `*.leetcode.com`: Read problem page and sync solve state.

## Troubleshooting

### Extension changes not visible

- Run `npm run build`.
- Reload extension from `chrome://extensions`.
- Reopen popup.

### Duplicate solved entry shown

- Reload extension and sync once.
- Current logic deduplicates same-day entries by problem slug.

### Sync not updating

- Ensure you are logged into LeetCode in the same Chrome profile.
- Check host permissions are granted.
- Retry from Profile tab.

## Current Status

The extension includes:

- Daily dedupe safeguards
- Daily new solved progress bar
- Profile-total baseline rollover
- Folder workflow for revision and interview prep

## Future Improvements

- Export/import data (JSON/CSV)
- Reminder scheduling for revision-needed problems
- Advanced filters by tags, difficulty, and status
- Multi-profile support

## Contributing

1. Fork the repository.
2. Create a feature branch.
3. Commit and push changes.
4. Open a pull request.

## License

No license file is currently defined in this repository.
# Leetcode-Tracker-extention

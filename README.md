# CampusConnect — Workshop Finder

- Student Name: Shaloom Raouf
- SAP ID: 70144112
- Semester: 7th
- Section: T
- Tech Stack: HTML5, CSS3, Vanilla JavaScript

## Setup and Run Instructions
1. Extract the submission ZIP folder.
2. Open `index.html` directly in any modern web browser (Chrome, Edge, or Firefox).
3. No build step, backend server, or external package installation is required.

Completed Features
- Workshop Catalog: Displays all 6 workshops (`W01` to `W06`) with title, category, venue, and live seat counts.
- Details View:Clicking "View details" opens a modal showing the workshop ID and all fields, with buttons to close or return to the workshop list.
- Search and Filter:Case-insensitive, trimmed title search combined with category filtering (`All`, `Web`, `Design`, `Tools`) using AND logic. Includes a Reset filters button that restores all workshops without resetting registered seats.
- Validated Registration:Validates non-empty trimmed full name, valid email format, and semesters 4–8. Blocks registration when a workshop has 0 seats (`W03`).
- Live Seat Updates: Reduces only the selected workshop's seats by 1 on valid registration and displays the attendee's name, email, and workshop title safely as plain text.
- Responsive & Accessible UI: Works across 375px mobile and 1366px desktop viewports without horizontal overflow, with visible labels, keyboard access, and focus states.

## Known Issues
- Registration state is held in browser memory only, so reloading the page resets seat counts to their initial values.

## Sources and Libraries Used
- Google Fonts (`DM Sans` and `Playfair Display`) with system sans-serif/serif fallbacks.
- Inline SVG icon for the search input field.
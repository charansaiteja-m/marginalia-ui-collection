# Marginalia | CS Study Lab

**Assignment 2 · Web UI Template Collection**  
**Individual submission:** Charan Sai Teja Mannemala

**Selected category:** AI Interfaces

Marginalia demonstrates four interactive study interfaces in HTML, CSS and vanilla JavaScript. All explanations come from a local question bank.

[Try the four study templates](https://charansaiteja-m.github.io/marginalia-ui-collection/)

## Open the project

Download or clone the repository and open `index.html` in a browser. Select any template on the home page. No server, account or packages are required.

| Template | What to demonstrate |
| --- | --- |
| AI Chat · Study Chat | Open Binary search, select **Trace a search**, and press **Ask**. Switch notebooks and return to see the conversation remain in place during the session. |
| AI Search · Prompt Library | Filter by topic or search for a word such as **recurrence**. Expand a result to read its explanation. |
| AI Response Cards · Flashcards | Reveal the answer, then select **Next**. Choose a topic to focus the deck. |
| AI Content Generator · Revision Planner | Choose topics and a duration, build a timed plan, then check a task to update progress. |

Study Chat uses a dark conversation workspace. Prompt Library uses a lime-accented editorial search layout. Recall Studio uses stacked peach and plum cards. Session Planner uses a blue planning dashboard with a checklist beside the controls on desktop. Shared layout rules live in `style.css`, template-specific styles in `themes.css`, and study data in `topics.js`. The home page links to each standalone template. At phone widths the template cards stack and the Study Chat notebook controls move above the conversation.

## Design references

- [IBM Carbon left panel guidance](https://v10.carbondesignsystem.com/components/UI-shell-left-panel/usage/) describes navigation for frequently switched destinations. Study Chat applies that pattern to notebooks.
- [Android Developers chip guidance](https://developer.android.com/develop/ui/compose/components/chip) describes contextual suggestions. Study Chat uses editable prompt suggestions before submission.

## Previews

![Desktop collection](previews/desktop.png)

![Mobile collection](previews/mobile.png)

## GitHub workflow

Use the repository’s **Pull requests** tab to see the original Study Chat contribution, the mobile fix and the expansion to four templates.

## Problem statement and objectives
Study notes, search, flashcards and planning are often fragmented. Marginalia demonstrates four focused, responsive study-interface patterns.

## Project features and technology stack
Study Chat, Prompt Library, Flashcards and Revision Planner use HTML, CSS, vanilla JavaScript and a local question bank. These are interactive AI-style templates, not live AI services.

## Frontend and backend architecture
The gallery links to standalone template pages. Shared styles and local study data drive the interfaces in the browser. No backend server is implemented.

## Supabase integration and database schema
Not applicable to this UI template assignment. No online database is implemented.

## Authentication and authorization
No user registration, login or account sessions are implemented.

## API endpoints and AI integration
No server API or live LLM integration. Responses are based on the local question bank.

## Project folder structure
- `index.html` — gallery.
- `study-chat.html`, `prompt-library.html`, `flashcards.html`, `revision-planner.html` — templates.
- `style.css`, `themes.css`, `gallery.css` — styles.
- `topics.js` — study data.
- `previews/` — interface screenshots.

## Installation and environment variables
Open `index.html` after cloning/downloading. No packages, keys or environment variables required.

## Application screenshots and deployment
See existing Previews above. [GitHub Pages site](https://charansaiteja-m.github.io/marginalia-ui-collection/).

## Future enhancements
Expanded study content, accessibility checks, progress persistence and optional authenticated backend/AI integration.

## References and documentation
See Design references above and [MDN Web Docs](https://developer.mozilla.org/en-US/).

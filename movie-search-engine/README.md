# Movie Search Engine

A movie search interface with a dark card, orange search button and initial empty state based on the supplied reference.

## Features
- Instant local search across 50 curated movie titles, years and genre labels
- Optional live OMDb title search (first result page) with poster display
- Loading, no-result and API-error states
- Network timeout and local fallback
- Responsive results grid

## Optional live search
Obtain your own OMDb API key at https://www.omdbapi.com/apikey.aspx and enter it in **Search settings**. It is stored only in sessionStorage, not in the source files. Live results require internet access and a valid key. The bundled demo catalog works offline and does not require TMDB or any external service. Local entries have text-only poster placeholders. A browser-side key is visible to the browser; a production service should keep secrets on its backend.

Try `Batman`, `Inception`, `Avengers`, or `3 Idiots`.

## Run locally
Open `index.html` in a browser, or run `python -m http.server 8000` in this folder and visit `http://localhost:8000`. No build or package installation is required.

## Files
- `index.html` — structure
- `style.css` — responsive styling
- `script.js` — interactions

## Deploy with GitHub Pages
Create a repository named `movie-search-engine`, upload these files to its root, then select **Settings → Pages → Deploy from a branch → main / (root)**. Save.

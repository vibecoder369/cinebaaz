# CineScope

**Discover. Explore. Experience Cinema.**

CineScope is a responsive movie-discovery site built with plain HTML, CSS, and JavaScript. Browse a sample movie library, filter by genre, search titles, read movie details, find trailers on YouTube, and save a personal watchlist in your browser.

## Run locally

Open `index.html` in a browser. No build step, package manager, server, or API key is required. The sample library is included in `app.js`; movie artwork and Google Fonts load from external image/font services when an internet connection is available.

## Optional live movie data

1. Create a free TMDB account and request an API key from [TMDB API settings](https://www.themoviedb.org/settings/api).
2. Open CineScope and select the settings icon.
3. Paste your key and choose **Save & load movies**.

The key is stored in this browser's local storage and is used directly by the browser to call TMDB's public API. Do not enter a private service key on a shared device. Choose **Use sample movies** to remove the key and return to the built-in library. If a live request fails, CineScope reports the error and falls back to the sample films.

Movie posters and the featured backdrop are served from TMDB's image CDN. This product uses TMDB images and optional API data but is not endorsed or certified by TMDB. Movie trailers open YouTube search results; the site does not host or stream movies.

## GitHub Pages

This is a static site with no build process. In the repository's **Settings → Pages**, select the `main` branch and `/ (root)` as the publishing source. Once deployed, the site is available at the GitHub Pages URL for the repository.

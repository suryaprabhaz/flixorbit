# FlixOrbit

Movie discovery in a single HTML page. Browse weekly trends, top-rated movies, action and comedy or keep a watchlist in the current browser.

## Find a release

Search a movie title with two or more characters. Try Dune with 1984 and 2021. TMDB filters by original release year. Rating and release-date sorts apply to the first returned page and reuse the same results. Choosing relevance restores provider order.

Open a movie for the synopsis, available metadata, cast and related titles. Streaming listings prefer India and fall back to the US, with the market shown. Availability is supplied by JustWatch through TMDB. A YouTube trailer loads only after you request it. Escape closes details first and search second.

## Start locally

```sh
git clone https://github.com/suryaprabhaz/flixorbit.git
cd flixorbit
python -m http.server 8000 --bind 127.0.0.1
```

Visit http://127.0.0.1:8000. There is no bundler or runtime framework. The browser needs network access for artwork and catalog requests. Use the GitHub Pages workflow to deploy the static page from main.

## Verification

- Switch titles rapidly under a throttled connection. Only the last request should populate the grid.
- Open a movie without a trailer, then another with one. Confirm that controls reflect the current film.
- Use Tab and Enter on a result. Try the watchlist action separately from opening details.
- Reload after changing My List. Browsers that block storage keep changes only for the visit.

## Data and limitations

Search terms go to TMDB. Watchlist entries stay in the browser. The public demo configuration is visible in page source. Never embed private credentials. Use a server-side integration for private keys. See [security guidance](SECURITY.md).

This product uses the TMDB API but is not endorsed or certified by TMDB. Movie artwork and provider data belong to their respective owners. Source code is distributed under the [MIT license](LICENSE).

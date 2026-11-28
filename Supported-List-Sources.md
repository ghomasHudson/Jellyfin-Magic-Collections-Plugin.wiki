Open **Dashboard → Plugins → Magic Collections**, then paste one link per field under **Source list URLs** and select **Save**. Use the full list address from your browser, not the site's homepage, a profile, or an individual movie link.

## Letterboxd

Use a public list page like [Letterboxd's Top 500 Films](https://letterboxd.com/official/list/letterboxds-top-500-films/). Magic Collections can't read private lists or watchlists from Letterboxd.

## MDBList

Use a public movie or show list page like [Top Movies of the Week](https://mdblist.com/lists/garycrawfordgc/top-movies-of-the-week), not its JSON export. The plugin doesn't read interactive JustWatch streaming charts.

## British Film Institute (BFI)

Use a BFI page under `/lists/`, like [10 great documentaries that play like thrillers](https://www.bfi.org.uk/lists/10-great-documentaries-that-play-like-thrillers). The plugin looks for film titles and release years in the headings and image captions. It can't read every BFI article as a list.

## Steven Lu Popular Movies

Use the [Popular Movies JSON feed](https://popular-movies-data.stevenlu.com/movies.json) or a feed filtered by review score. The [Popular Movies project](https://github.com/sjlu/popular-movies#readme) lists the feed addresses. Copy the feed address, not the GitHub project address.

## Trakt

Try the [Popular Movies chart](https://app.trakt.tv/discover/popular?mode=movie) without signing in. See [Trakt lists and charts](Trakt-Lists-and-Charts) for more public links and help connecting your account.

## How Jellyfin titles match

The plugin matches movies and whole TV series, not individual seasons or episodes. For most sources, the entry and the Jellyfin item must have the same media type and share at least one external ID. For example, a movie can match if it has the same TMDb ID in Jellyfin and on the list.

IMDb IDs can help match titles, but the plugin can't read lists from IMDb itself.

BFI is the exception: the title and release year need to match exactly one movie in your library. If two movies in Jellyfin have the same title and year, the plugin skips that entry.

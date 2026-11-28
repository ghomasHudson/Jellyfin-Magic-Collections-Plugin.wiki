## The plugin or sync task doesn't appear

- If the plugin isn't listed under **Available** or **Catalog**, open **Manage Repositories**. Make sure the repository is enabled and uses the [correct URL](Getting-Started#1-install-magic-collections).
- Your Jellyfin server needs to reach GitHub to load the plugin catalog. If Jellyfin runs in Docker, check that the container can reach GitHub, even if the link works in your browser.
- If you installed the plugin but can't find its settings or sync task, restart your Jellyfin server. If it's still missing, check the server version and look for startup errors in **Dashboard → Logs**.

## The task ran but the collection is missing or empty

1. Reopen **Magic Collections** and check that the URL is still there. A red outline means the plugin doesn't recognize the link format. Compare it with the [supported examples](Supported-List-Sources). A recognized address can still point to a list that is private, missing, or temporarily unavailable.
2. Pick one title on the source list and look it up in Jellyfin. If it's missing, add it to your library and scan the library first.
3. In Jellyfin, open the movie or series menu and select **Edit metadata**. Check that it has a correct external ID, such as an IMDb or TMDb ID. Use **Identify** to correct a wrong match, then run **Sync Magic Collections** again. For BFI lists, check the movie's title and release year instead.

If a list loads successfully but nothing matches, the plugin won't create a new collection. An existing collection for that list becomes empty. If the plugin can't read the list, it leaves that collection unchanged. The log can help tell those cases apart.

## A collection isn't updating

- Check **Scheduled Tasks** for the last run of **Sync Magic Collections**. If you changed the trigger or time zone, confirm when it will run again, or run it now with the play button.
- If the log shows a timeout or a rate limit, wait before retrying. For a private Trakt list, confirm you're [connected as the owner](Trakt-Lists-and-Charts#connect-your-trakt-account).
- If a failed list stops the task, you can remove that URL and sync the other lists while you troubleshoot. Removing the URL keeps its existing collection.
- If a Letterboxd film's external ID changed, run **Clear Magic Collections Cache** in **Scheduled Tasks**, then run **Sync Magic Collections** again. This clears saved Letterboxd film IDs without changing collections. It won't fix an unsupported link.

## Check logs or report a problem

1. In Magic Collections settings, expand **Advanced**, turn on **Enable verbose logging**, and select **Save**.
2. Run the sync again. In **Dashboard → Logs**, open the current server log and look at entries from that run. Search for `MagicCollections` or `Collection membership`. The extra messages show how many entries were available for matching and how many matched.
3. Turn verbose logging off when you've finished.

If you still need help, [open a GitHub issue](https://github.com/ghomasHudson/Jellyfin-Magic-Collections-Plugin/issues). Include your Jellyfin Server and plugin versions, the type of list, what you expected, and the relevant log lines. Issues are public: remove private list URLs, account details, tokens, and one-time responses before posting.

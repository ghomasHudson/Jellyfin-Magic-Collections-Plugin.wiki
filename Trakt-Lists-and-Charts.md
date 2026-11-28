Public Trakt lists and charts work without signing in. Connect your Trakt account only if you want to import private lists you own, your watchlist, or personalized recommendations.

## Try a public source

Paste a link under **Source list URLs** in the Magic Collections settings, select **Save**, and run **Sync Magic Collections** from **Dashboard → Scheduled Tasks**.

- For a public list made by a Trakt user, try [Open Your Eyes](https://app.trakt.tv/users/justin/lists/open-your-eyes). Both `app.trakt.tv` and older `trakt.tv` user list links work.
- For a public smart list, try [Hidden Gems](https://app.trakt.tv/lists/smart/view/hidden-gems-6ae39104c63e248a). The plugin can't read private smart lists.
- For a chart, try [Popular Movies](https://app.trakt.tv/discover/popular?mode=movie), [Popular Shows](https://app.trakt.tv/discover/popular?mode=show), [Trending Movies](https://app.trakt.tv/discover/trending?mode=movie), or [Trending Shows](https://app.trakt.tv/discover/trending?mode=show). The plugin checks up to the first 100 entries on each chart. Use the links as shown, without adding filters.

## Connect your Trakt account

You connect one Trakt account for your Jellyfin server. **A private Trakt list does not become a private Jellyfin collection.** If you share your server, anyone who can open the collection may see its name, description, and matching titles. The same goes for your watchlist and recommendations. Read the [privacy policy](Privacy-Policy) before connecting.

1. Open **Dashboard → Plugins → Magic Collections**. Expand **Trakt** and select **Connect Trakt**. Leave the Client ID override blank unless you're using your own Trakt app.
2. Select **Open Trakt and approve access**, then sign in on Trakt and approve the request.
3. On the page that opens after approval, select **Copy response**. Return to the same Jellyfin tab, paste it into **One-time Trakt response**, and select **Finish connecting**.
4. Check that Jellyfin displays the correct Trakt account. Add one of the links below, select **Save**, and run **Sync Magic Collections**.

If the one-time response expires, start again with **Connect Trakt**. Never share the response.

## Add a private list you own

Open the list on Trakt and copy its address from the browser. Use the list page under `/users/<user>/lists/<list>`. The connected account must own the list, even if another account can open it on Trakt.

## Add your watchlist or recommendations

For your watchlist, paste `https://app.trakt.tv/users/me/watchlist`. The `me` link uses the connected Trakt account. Matching titles appear in **Trakt Watchlist**.

For recommendations, open **Discover → Recommended** on Trakt. Pick movies, shows, or both, then copy the page address. You can filter by rating, runtime, or genre. Remove any other filters before copying the link. The plugin checks up to 100 recommendations for matches.

If you switch Trakt accounts, the new account's watchlist and recommendations go into separate collections. The previous collections remain in Jellyfin.

## Disconnect Trakt

In the plugin settings, expand **Trakt** and select **Disconnect Trakt**. Public lists still work. Disconnecting stops account-based reads but leaves your saved links and collections in place. To remove those imports, [remove the links and delete the collections in Jellyfin](Managing-Collections#stop-syncing-a-list).

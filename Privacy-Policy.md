# Jellyfin Magic Collections privacy policy

Last updated: November 27, 2026

Magic Collections runs on your Jellyfin server. It reads lists your server administrator chooses and matches movies and shows to your library on that server. The plugin does not send your library, playback history, or Trakt credentials to the plugin maintainer. It has no advertising or usage analytics.

## What Trakt receives

Public lists and charts work without a Trakt account. Trakt sees which list or chart your server requests, your server’s IP address, and the client ID that identifies the app.

If you choose **Connect Trakt**, you sign in on Trakt. The plugin never asks for your Trakt password. Trakt redirects your browser to a page hosted by GitHub Pages. GitHub receives your browser’s IP address and the callback URL, which contains a one-time code and a value used to verify the sign-in request. You copy that response into Jellyfin. Your server, not the callback page, exchanges the code with Trakt for access and refresh tokens.

The plugin uses those tokens to identify the connected account and read sources you select, such as your private lists, watchlist, or recommendations. It does not report what you watch, submit ratings, or change your Trakt lists. See the [Trakt privacy policy](https://app.trakt.tv/privacy) and [GitHub privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) for how those services handle requests.

If you choose another list provider, your server contacts that provider and may also request artwork from its image host. Those services receive the server’s IP address and the requested URL, not your Trakt tokens.

## What stays on your server and who can see it

Jellyfin keeps your selected source URLs in the plugin settings. For a connected account, the plugin saves the Trakt username, account identifier, client ID, tokens, and token expiry in a file on your server. This lets scheduled syncs run without asking you to sign in again. Anyone with access to that file or a backup could read the tokens.

**A private Trakt list does not become a private Jellyfin collection.** People who can view the collection in Jellyfin may see its name, description, and matching titles, even if they cannot see the original list on Trakt.

## Disconnecting and deleting data

In **Dashboard → Plugins → Magic Collections → Trakt**, select **Disconnect Trakt** to delete the local connection file and stop account-based reads. The plugin also asks Trakt to revoke the token. If that request fails, remove Magic Collections from your connected apps in Trakt.

Disconnecting does not delete saved URLs or collections. To stop syncing a source, remove its URL from the plugin settings and select **Save**. To remove the imported name, description, and membership, delete the collection in Jellyfin. Older logs or backups may retain data until your server administrator deletes them or their retention period ends.

If someone else runs your Jellyfin server, contact that administrator to request deletion. The plugin maintainer cannot delete data from your server. For questions about this policy, use the [project’s issue tracker](https://github.com/ghomasHudson/Jellyfin-Magic-Collections-Plugin/issues). Issues are public: do not post tokens, sign-in responses, or private list URLs.

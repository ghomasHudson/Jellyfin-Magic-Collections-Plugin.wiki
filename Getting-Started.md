Set up Magic Collections on your Jellyfin server, then turn a public list into your first collection.

## Before you start

Open your server in a browser and sign in with your Jellyfin admin account. Check your server version on the **Dashboard**: Magic Collections is built for Jellyfin Server 10.11.5.

## 1. Install Magic Collections

1. In the Jellyfin menu, open **Dashboard**. Go to **Plugins → Manage Repositories** and select **New Repository**. If your interface has a **Repositories** tab instead, open it and select **Add**.
2. For **Repository Name**, enter `Magic Collections`. For **Repository URL**, paste:

   ```text
   https://raw.githubusercontent.com/ghomasHudson/Jellyfin-Magic-Collections-Plugin/main/manifest.json
   ```

3. Select **Add** (or **Save**), then return to **Plugins**.
4. Under **Available** (or **Catalog**), search for **Magic Collections**. Open it and select **Install**.
5. On the **Dashboard**, select **Restart**. If you run Jellyfin in Docker, you can restart the container instead.

## 2. Add your first list

1. In **Dashboard → Plugins**, open **Magic Collections** and select **Settings** if shown.
2. Under **Source list URLs**, paste the address of a list. To try Trakt's **Popular Movies** chart without signing in, use:

   ```text
   https://app.trakt.tv/discover/popular?mode=movie
   ```

   If you don't have any movies from that chart, pick a [supported list](Supported-List-Sources) that includes a title you already have.
3. Select **Save**. You can add another list in the next blank field.

## 3. Run the first sync

Syncing reads your saved lists and finds the matching titles in Jellyfin.

1. Open **Dashboard → Scheduled Tasks** and find **Sync Magic Collections**.
2. Select the play button next to the task to run it now.
3. When the task finishes, open **Collections** from Jellyfin's home screen. Look for **Popular Movies**, or the name of the list you chose.

The plugin only creates the collection if at least one title matches. If you don't see it, [check the list and your library](Troubleshooting#the-task-ran-but-the-collection-is-missing-or-empty).

By default, your server syncs every day at 03:00 in its local time, even when your browser is closed. You can [change the sync schedule](Managing-Collections#change-the-sync-schedule) in **Scheduled Tasks**.

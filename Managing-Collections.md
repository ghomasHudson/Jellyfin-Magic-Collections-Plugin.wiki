## Change the sync schedule

Jellyfin runs **Sync Magic Collections** every day at **03:00 in the server's time zone** by default.

1. Open **Dashboard → Scheduled Tasks → Sync Magic Collections**.
2. Select **Add Trigger** and choose when Jellyfin should run the task.
3. Remove the old trigger if you want to replace the default run.

To sync without waiting, select the play button next to **Sync Magic Collections** in the task list.

## What happens to items I add by hand?

A managed collection is a collection that Magic Collections updates from a list URL. Each successful sync keeps only the titles that are both on the source list and matched in your library. Titles you add by hand can be removed at the next sync. **Removing a title from a collection doesn't delete its media files or take it out of your library.**

If the list provides a description, the plugin copies it to the collection and can overwrite your edits. For a collection you want to curate yourself, keep it separate from the plugin.

## Stop syncing a list

1. Open **Dashboard → Plugins → Magic Collections** and clear the list's URL under **Source list URLs**.
2. Select **Save**. The existing collection remains in Jellyfin but no longer syncs from that list.
3. If you don't want to keep it, delete the collection itself from **Collections**. If you delete it before removing the URL, the next successful sync can create it again.

## Change collection posters

In the plugin settings, expand **Poster**. **Background image** and **List name** are on by default. **Icon** adds the source site's icon when available and is off by default. A source without usable artwork can get a black background. Turn off all three options to stop generating new posters.

These settings don't change existing posters, including custom artwork. To regenerate just one poster, remove the collection's primary image in Jellyfin, then run **Sync Magic Collections**.

**Warning:** The **Clear Magic Collections Posters** task removes primary posters from all managed collections, including custom artwork. Back up any posters you want to keep. With at least one poster option on, **Sync Magic Collections** will generate new posters for lists it successfully syncs.

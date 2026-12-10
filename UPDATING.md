# Updating Uncatalog

Uncatalog is portable. Updating it means using a newer app folder while keeping the workspace that holds your local history.

## What stays with you

Your `Uncatalog Data\` folder holds your session history, comparison snapshots, settings, and temporary working files. Your original archives and exported folders stay where you chose to keep them.

The app itself is separate. You can replace it without losing your saved sessions.

## Update safely

1. Close Uncatalog.
2. Download the new ZIP from the Uncatalog release page.
3. Extract it into a new folder such as `Uncatalog V1.0.1`.
4. Open the new app and choose your existing `Uncatalog Data\` folder in **Workspace settings**. If you keep the data folder beside the app, you may instead copy the whole `Uncatalog Data\` folder into the new app folder before opening it.
5. Confirm your Recent sessions are visible and open one if you want to check it.
6. Once you are satisfied, remove the old app folder. Do not remove the `Uncatalog Data\` folder.

## Database updates

Some releases may need to update the local database that stores session history. Before that happens, Uncatalog creates a complete copy in `Uncatalog Data\backups\`.

The update is applied as one operation. If it cannot finish, the database remains at its earlier version. The older app will not open a workspace that has already been updated by a newer app. If you need to go back, restore the newest backup from `Uncatalog Data\backups\` before opening the workspace with the older app.

## Need a fresh start?

Choose a new empty workspace folder in **Workspace settings**. This does not delete the existing workspace. You can return to it later by choosing its folder again.

## Renaming or cleaning the workspace folder

Close Uncatalog before renaming, moving, or deleting anything inside your workspace folder (`Uncatalog Data\`):

- **Renaming the folder:** The app still works with any folder name. Point **Workspace settings** to the renamed folder to see your saved sessions again. If you rename the default folder without updating Workspace settings, Uncatalog creates a new empty `Uncatalog Data\` folder at the default path until you point it to the renamed one.
- **Removing `staging\` (temporary files):** The app still works. Saved session history, manifests, and **Session comparison** continue to work, though previewing or exporting components from those older sessions requires re-inspecting the source archives.
- **Removing `backups\`:** The app still works, though automatic pre-upgrade database backups are removed.
- **Removing `library.sqlite`:** The app still opens and creates a fresh empty database, but all saved session history, comparison manifests, and security review decisions are lost.

## Updates and privacy

Uncatalog does not download updates by itself and does not send workspace information anywhere. Check the Uncatalog release page when you want to see whether a newer version is available.

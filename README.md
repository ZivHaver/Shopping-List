# רשימת קניות

A simple Hebrew shopping list. Single HTML file, no build step, no server.

- Tap an item to mark it (green = need to buy). Marked items stay at the top.
- Type in **חיפוש…** to filter.
- Type in **הוסף פריט…** and press Enter or **+** to add an item (it's added marked).
- Trash icon deletes an item; **ביטול** in the popup undoes it.

The list is saved in the browser (localStorage). With `firebase-config.js` filled in and a Google sign-in,
it also syncs between devices through Firestore. Access rules are in `firestore.rules`.

## Hosting on GitHub Pages

Repo → Settings → Pages → Source: *Deploy from a branch* → `main` / `(root)` → Save.
The app will be at `https://<your-username>.github.io/<repo-name>/`.
On a phone, open it and use "Add to Home Screen" to get an app icon.

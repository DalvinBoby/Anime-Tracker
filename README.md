# Anime Clock

Works out how long you need to catch up on this week's anime, based on the speed you watch each show at. It reads your watching list from [AniList](https://anilist.co) and saves your progress back to it.

**Live site:** https://dalvinboby.github.io/Anime-Tracker/

## Features

- **Time left this week:** adds up every episode that has aired and you haven't watched, at the speed you've set for each show. Each episode counts as 21 minutes, which leaves out the intro and outro.
- **Weekly schedule:** shows only the series you're watching, sorted by day and air time. You can move between weeks.
- **Your own speeds:** shows start at 1×. Add or delete the speed buttons shown on every show, from 0.25× to 10×. Each speed gets its own colour, which you can change. The list and colours are saved in each browser.
- **AniList sync:** ticking an episode updates your AniList progress, and undo puts it back. Changes made on one device show up on the others.
- **Finale ratings:** ticking a final episode asks for a score out of 10 and an optional comment.
- **Laptop and phone layouts:** seven columns on wide screens, and a single list with finished days folded away on screens 700px wide or less.
- **Manual titles and MAL import:** add shows by name, or paste a MyAnimeList XML export.

## Using it

1. Open the [live site](https://dalvinboby.github.io/Anime-Tracker/).
2. Select **Connect AniList** and approve access.
3. Tick episodes off as you watch them.

Connect once on each device you use.

## How it works

Everything is in one `index.html` file, written in plain HTML, CSS and JavaScript. There is no build step, framework or backend.

| Data | Where it's kept |
|---|---|
| Episode progress and scores | AniList list entry |
| Comments and speeds | AniList notes, with speed stored as a tag such as `[ac:1.5]` |
| Login token, saved schedule, hidden shows, manual titles | The browser's `localStorage` |

- **Login** uses AniList's OAuth implicit grant. The token stays in your browser and is never sent anywhere except AniList.
- **Schedule and list data** come from the [AniList GraphQL API](https://docs.anilist.co). Shows are matched by AniList ID. Manual titles and MAL imports can also match by similar name.
- **Before each progress or speed change**, the app re-reads the AniList entry, so an update from another device isn't overwritten.
- **Requests** are spaced out and the schedule is reused for up to an hour, to stay within AniList's rate limit.

## Running your own copy

1. Fork or clone this repo.
2. Create a client at [anilist.co/settings/developer](https://anilist.co/settings/developer). Set its redirect URL to the exact address you'll open the app from, such as `http://localhost:8080/`.
3. In `index.html`, replace the value of `CLIENT_ID` with your client's ID. It isn't a secret.
4. Start a local server in the repo folder, then open http://localhost:8080/:

   ```
   python -m http.server 8080
   ```

Opening `index.html` directly as a file won't work, because AniList can't redirect back to a `file://` address.

To host it, turn on GitHub Pages for the `main` branch and change the redirect URL to your Pages address.

## Limitations

- Finales are only recognised when AniList lists the show's total number of episodes.
- Shows that aren't on your AniList watching list are saved on that device only.
- Films are left out of the schedule.
- Comments and speed tags may be visible on your AniList profile if your list is public.

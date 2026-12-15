# Mat notes

A single-page jiujitsu training log. Type rough notes after class and it formats them into clean Markdown, then commits them to a private notes repository through the GitHub API. It can also browse past sessions by date and search everything you've trained.

- App: `index.html`, with no build step and no dependencies apart from Google Fonts.
- Data: nothing is stored here. Notes live in the notes repository chosen in the app's Settings.
- Access: paste a fine-grained GitHub token (Contents: read and write, limited to the notes repository) into Settings. It is kept only in that browser's local storage.

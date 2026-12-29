# Fiction Picker

A simple, private reading-list randomizer for those moments when you have too many books to choose from.

## Screenshot

![Fiction Picker showing a sample reading list and a named saved selection](screenshot.png)

*Example books shown for illustration. Your own copy starts empty.*

## Getting started

1. Download or clone this repository.
2. Open `index.html` in your web browser.
3. Add your own books under **Manage your collection**, one book per line in this format:

   ```text
   Book title | Author name
   Another book | Another author
   ```

   You can also import a plain text file with the same format.
4. Click **Use updated list**.
5. Choose 1–5 suggestions and click **Surprise me**.

## Features

- Random suggestions without duplicates within a draw.
- Save named selections (such as a monthly reading list), and revisit them later.
- Import and export book lists; export and restore saved selections as JSON.
- No dependencies, accounts, server, analytics, or external services.

The app starts with an empty collection. It doesn't connect to Kindle or any other reading platform. Book lists and named selections are stored in the local browser, not sent to a server or saved in this repository. Use the same browser and file location and export backups regularly; browser storage can be cleared or may not be available in every browser context.

## Run locally

Double-click `index.html`. If your browser restricts local file storage, you can serve the directory with a local HTTP server:

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000. Keep using the same address and port to access existing selections.

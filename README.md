# Fiction Picker

A simple, private reading-list randomizer for those moments when you have too many books to choose from.

Created by ChatGPT in collaboration with the repository owner.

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

## Build your reading list with ChatGPT

Already have a collection of PDFs, ebooks, or Kindle or Google Play Books titles? You can ask ChatGPT to help create a list instead of typing every title manually.

Try this prompt:

> Help me create a reading list for Fiction Picker. Use the titles and authors from my selected ebook collection, authorized local PDF/ebook folder, or a list or screenshots I provide. Include only the books in that collection, remove duplicates, and return a plain text file with one book per line in the format `Book title | Author name`. Do not guess missing titles or authors; flag anything uncertain for me to check.

Depending on the ChatGPT version, available integrations, computer access, and permissions, it may be able to read book metadata directly from a folder or your library app. If direct access is unavailable, provide an exported list of titles, screenshots of your collection, or a directory listing. You don't need to upload the full texts of your books.

Review the results for accuracy, then import the text file under **Manage your collection** and click **Use updated list**. Keep your personal book list private; there's no need to post it on GitHub.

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

# How to edit the Church180 visit page

This folder **is** the website at **https://visit.flchurch180.com**.
When you save (GitHub calls it "Commit changes") a file here, the live page updates by itself in about a minute. You don't need any other login.

## What's in here

| File | What it is |
|---|---|
| `index.html` | The whole page: all the words, links, service times, events, the video list, colours and layout. |
| `EDITING.md` | This guide. |

Almost every change you'll want (words, times, events, a new message video) is in `index.html`.

## Make a change with Grok (or any AI)

1. Open **https://github.com/kristinakaveckaite/church180-visit/blob/main/index.html** and sign in.
2. Click the **copy icon** ("Copy raw file") at the top right of the file to copy the whole page.
3. In Grok, paste it and say what you want, for example:
   > Here is my church landing page. Change the Christmas Eve service to 6 PM. Change nothing else, and give me back the complete file.
4. Copy Grok's **complete** answer (the whole file, from `<!DOCTYPE html>` to `</html>`).
5. Back on GitHub, click the **pencil icon** (Edit this file).
6. Click inside the text, press **Ctrl+A** (Mac: **Cmd+A**) to select everything, then paste Grok's version.
7. Click the green **Commit changes…** button, write a short note like "Christmas Eve time", and click **Commit changes** again.
8. Wait about a minute and refresh **visit.flchurch180.com**.

Tip: for a tiny change (one word, a phone number, a time) you can skip Grok. Click the pencil, press **Ctrl+F** to find the text, type the change, and commit.

## Change a picture

The pictures load from the church's main website (Squarespace), so they're links inside `index.html`.

1. On the repository's main page, click **Add file → Upload files**, drop in your picture (for example `easter.jpg`) and click **Commit changes**.
2. Then ask Grok: "In this page, replace the photo of the pastors with `/easter.jpg`. Give me back the complete file." and save `index.html` as above.

## Something went wrong? Undo it

Every saved version is kept, so nothing is ever lost.

1. Open **https://github.com/kristinakaveckaite/church180-visit/commits/main** to see the list of changes.
2. Click the change you want to undo, find `index.html`, click **⋯ → View file**, and copy the old version with the copy icon.
3. Edit `index.html` (pencil), paste the old version over everything, and commit.

Or just message Kristina and she can roll it back in one click on Vercel.

## Good to know

- If the page looks broken after a save, it's usually because the AI returned only part of the file. Paste the complete file again.
- Please don't delete or rename `index.html`.
- The visit form sends to info@flchurch180.com.

# My Little Diary

A private, personal journal website for everyday plans, thoughts, photos, creative ideas, and memories. This is a shareable copy of the project files; the website itself is kept unchanged.

## What it includes

- **Today:** mood check-in, priorities, schedule, notes, gratitude, and a photo memory.
- **Planner:** monthly and weekly calendars for tasks, plans, events, birthdays, and reminders.
- **Outfit inspiration** and **Memory gallery:** photo collections with captions, dates, tags, and notes.
- **Thoughts & journal:** dated writing pages, mood tags, prompts, and search.
- **Creative corner:** idea notes and a touch-friendly drawing canvas with color, pen size, eraser, and saved sketches.
- **Future plans:** a vision board, wish list, and bucket list.
- **Music & motivation:** song links, quotes, and affirmations. Music never autoplays.
- **My routines:** flexible daily or weekly targets for movement, meals, art, learning, or any rhythm you choose.
- Theme choices, local saving, and JSON backup import/export.

## Run it on your computer

1. Download or clone this repository.
2. Open this folder in File Explorer.
3. Double-click `index.html` to open it in your browser.

For a local web server, open a terminal in this folder and run `python -m http.server 8000`, then visit `http://localhost:8000`.

## Where your journal is saved

By default, entries are saved in the browser's local storage on the computer you are using. They are not shared with someone who opens the website link, and they do not automatically appear on another device. Use **Settings → Download my data** to keep a backup. Clearing that browser's site data can remove local entries.

Optional Supabase sign-in and cloud sync instructions are in [SETUP.md](SETUP.md). Online use requires setting up your own Supabase project and hosting. Do not put a service-role key or database password in the website.

## Inspiration pictures

Add your inspiration images to the `inspiration/` folder. See [inspiration/README.md](inspiration/README.md). They are references for people viewing this repository and are not used by the website.

## Project files

- `index.html` — page structure
- `styles.css` — colors, layout, and mobile-friendly design
- `app.js` — journal sections, interactions, and browser saving
- `config.js` — optional public Supabase project settings (blank by default)
- `SETUP.md` — local run and optional private cloud setup
- `BUILD_OVERVIEW.md` — how the project is put together
- `MADE_WITH_CHATGPT.md` — project brief and step-by-step creation notes

The GitHub repository can be named **My Little Diary**. To preserve the site exactly as created, leave the code files unchanged; the name in this README is the repository/project name, while the website's own heading remains as designed.

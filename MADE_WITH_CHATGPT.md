# My Little Diary — made with ChatGPT

## The project brief

I asked ChatGPT to build a beautiful, private, mobile-friendly website that feels like opening a personal journal. I wanted it to work as a planner, creative space, and memory book for the year, inspired by handmade scrapbook pages, cream paper, burgundy and red accents, doodles, calendars, habit trackers, and themed lists. The references were inspiration only, not content to copy. I also wanted to be able to change the theme and add my own photos.

The requested sections were:

1. A daily page with the date, mood or energy check-in, priorities, schedule, notes, gratitude, and a photo or memory.
2. Monthly, weekly, and daily planning for tasks, events, birthdays, and reminders.
3. An outfit inspiration gallery with photos, captions, tags, and notes.
4. Private dated journal pages with prompts, mood tags, and search.
5. A creative area for ideas and simple digital drawings with pen, color, eraser, and save controls.
6. Future plans including a vision board, wish list, goals, and bucket list.
7. Music links, favorite quotes, and affirmations, without autoplay.
8. A photo memory gallery with captions, dates, and tags.
9. Flexible routines for workouts, meals, learning, or creative practice, with gentle progress tracking.

I asked for a working site with clear navigation, helpful empty states, and layouts for both phones and computers. I also asked for sign-in and cross-device storage, clear setup steps, and no secrets in the code.

## How I made it with ChatGPT

1. **I described the idea.** I explained the journal feeling I wanted, the visual references, the nine sections, and my privacy and mobile requirements.
2. **ChatGPT inspected the project folder.** It was empty, so there was no existing framework or app to change.
3. **We chose a simple starting setup.** The site uses regular HTML, CSS, and JavaScript, so it can run without a build step. Supabase was included as an optional route for sign-in and private cloud sync.
4. **ChatGPT built the website.** It created the responsive journal layout, navigation, section pages, forms, theme choices, local saving, photo handling, planner, and drawing canvas.
5. **ChatGPT added setup notes.** The guide explains how to run the site, export a backup, and optionally connect Supabase with row-level security. The website contains no private service credentials.
6. **I prepared it for sharing.** I named the repository copy My Little Diary and added this README, build overview, and project brief. I can add my own inspiration pictures to the `inspiration/` folder before uploading it to GitHub.

## What is ready and what I still need to do

The site saves to the current browser on the current computer by default. This is suitable for using it on one PC, but browser storage is not a cross-device backup. I can download a JSON backup in Settings.

If I want sign-in and cloud sync later, I still need to create a Supabase project, add its URL and public anon key in `config.js`, run the SQL in `SETUP.md`, create my account, and host the site over HTTPS. I should never add a service-role key or database password to the website or GitHub.

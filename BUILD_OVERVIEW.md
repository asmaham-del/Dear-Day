# Build overview

## What was built

Dear Day is a single-page journal website made with plain HTML, CSS, and JavaScript. It has no build step, package manager, or framework requirement. It is designed to open locally in a desktop or mobile browser.

The navigation switches between nine journal areas. Most additions use a shared dialog form, and the browser stores the resulting journal data in local storage. Images are reduced in size in the browser before saving. A JSON export and import allow a person to back up or move their data manually.

## Main files

| File | Role |
| --- | --- |
| `index.html` | App shell, navigation, and dialogs |
| `styles.css` | Journal-inspired visual design and responsive layouts |
| `app.js` | Page rendering, forms, calendar, drawing, local persistence, and optional sync |
| `config.js` | Empty-by-default Supabase URL and public key settings |
| `SETUP.md` | Instructions and database policy for optional Supabase sync |

## Data and privacy

With the default blank configuration, journal data remains in the browser storage on that device. It is not stored by the static website host. Anyone visiting a shared website link gets their own browser storage and cannot see another person's local entries.

For cross-device sync, the owner can configure Supabase Auth and a database table protected by row-level security, then host the static files over HTTPS. The setup guide uses a public browser key and explicitly says not to publish a service-role key or database password. Create the owner's account and disable new sign-ups if the project should be limited to that person.

## Visual direction

The design uses warm cream paper, burgundy accents, soft rose and sage tones, serif headings, rounded cards, and small journal-like symbols. The inspiration images guide the mood rather than being copied into the interface. Mobile layouts use collapsible navigation, touch-sized controls, and stacked content.

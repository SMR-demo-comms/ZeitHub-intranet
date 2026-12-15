# Meridian Hub: demo intranet

A static intranet demo built for an interview showcase. It runs on GitHub Pages, and its content is edited in Pages CMS. All names, numbers and contact details are fictional.

## Where everything lives

| What you see | File to edit | In Pages CMS |
|---|---|---|
| Site name, home headline, quick links, key figures, spotlight, footer | `content/site.json` | Home page and site settings |
| News cards on the home page and the News page | `content/news.json` | News |
| "Coming up" events (past dates hide automatically) | `content/events.json` | Events |
| Pulse poll | `content/poll.json` | Pulse poll |
| Department hubs (add one and it gets its own page, e.g. `#finance`) | `content/hubs.json` | Department hubs |
| Wellbeing microsite | `content/wellbeing.json` | Wellbeing microsite |
| Training courses and progress | `content/courses.json` | Training courses |
| New team leader learning path | `content/learning-path.json` | Learning path |
| People directory | `content/people.json` | People directory |
| Design notes page for interviewers | `content/design-notes.json` | Design notes |
| Uploaded images | `images/` | Media |
| Layout, colours, fonts, illustration | `index.html` (code) | Not in the CMS |
| CMS forms | `.pages.yml` | Not in the CMS |

## Editing content

1. Go to https://app.pagescms.org and sign in with GitHub.
2. Open this repository.
3. Pick a section in the sidebar, edit, and press Save. Each save is a commit.
4. GitHub Pages republishes in about a minute.

## Brand

Colours come from the Canva palette: Deep Navy `#12324A`, Clear Teal `#007A6E`, Sarah Pink `#D95C8A`, Warm Cream `#F6F1E8`, Accessible Berry `#B33F6A`, Deep Teal `#00665D`, plus the tints. Sarah Pink is decoration only. Text and buttons use Berry and Deep Teal so they pass WCAG AA contrast. Headings are DM Serif Display and body text is Inter.

## Run it locally

The page loads its content with `fetch`, so opening `index.html` straight from disk won't work. Run `python3 -m http.server` in this folder and open http://localhost:8000.

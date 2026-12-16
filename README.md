# ZeitHub: demo intranet

A static intranet demo built for an interview showcase. It runs on GitHub Pages, and its content is edited in Pages CMS. All names, numbers and contact details are fictional.

## Where everything lives

| What you see | File to edit | In Pages CMS |
|---|---|---|
| New pages built from sections (text, images, videos, icon cards, callouts) | `content/pages.json` | Pages (page builder) |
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

## Images, icons and video

- **Images:** upload in any image field (news, hubs, pages, people). Always fill in the alt text: describe what the image shows.
- **Icons:** pick one of 19 built-in icons from a list, or upload your own small image as an icon.
- **Video:** paste a YouTube, Vimeo or Microsoft Stream (SharePoint) link into a video field. The site turns it into an embedded player.
- **New pages:** in Pages (page builder), add a page, give it an address such as `benefits`, and stack sections. Tick "Show in main menu" to add it to the navigation.

## Adding a colleague story (blog post)

1. In Pages CMS open **News** and add an item.
2. Set Category to **Colleague stories**, and fill in the headline, date and short summary. The summary shows on the card.
3. Add a photo with alt text and a caption, plus the author's name and role.
4. Under **Full story**, add sections: Text, Pull quote, Image, Video, Cards with icons or a Callout banner.
5. Save. Any news item that has Full story sections becomes clickable and opens as its own article page. Items without them stay as simple cards.

## Fonts and dyslexia-friendly design

The site follows the British Dyslexia Association style guide:

- Sans-serif fonts, both free under the SIL Open Font License (no licence needed): **Plus Jakarta Sans** for headings, for a polished, modern look, and **Atkinson Hyperlegible Next** for body text, designed by the Braille Institute so that similar letters (b/d, I/l/1) are easy to tell apart.
- 18px body text, 1.6 line spacing, slightly wider letter and word spacing.
- Cream background rather than bright white, left-aligned text, no italics and no all-caps.
- The **Aa** button in the header lets each reader switch on larger text and extra spacing. The browser remembers the choice.

## Brand

Colours come from the Canva palette. **Charcoal Ink `#1F2933` is the dominant colour** (header, menu, page banners, home hero, footer, text). **Slate `#52606D`** and **Deep Navy `#12324A`** are accents (figures band, menu hover, section headings, selected filters, secondary buttons, the globe). Also Clear Teal `#007A6E`, Sarah Pink `#D95C8A`, Warm Cream `#F6F1E8`, Accessible Berry `#B33F6A`, Deep Teal `#00665D`, plus the tints. Sarah Pink is decoration only. Text and buttons use Berry and Deep Teal so they pass WCAG AA contrast. Headings use Plus Jakarta Sans and body text uses Atkinson Hyperlegible Next.

## Run it locally

The page loads its content with `fetch`, so opening `index.html` straight from disk won't work. Run `python3 -m http.server` in this folder and open http://localhost:8000.

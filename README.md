# Pranith & Shalini — Wedding Invitation

Thursday, 04 March 2027 · Muhoortham 11:30 AM – 12:15 PM (IST)
Bride's Residence: Veluthan House, P.O. Melur, Dharmadam

Plain HTML, CSS and JavaScript. No build step.

## Before sharing the link (1 step)

1. **Site address** – already set to `https://pranith-shalini.vercel.app/` in `index.html`.
   If the address changes, find and replace it there.

## Couple portraits

`assets/images/gallery/groom.jpg` and `bride.jpg` are in place. To change one, overwrite it with a
3:4 portrait photo under the same name.

## Photo gallery (currently hidden)

The gallery section is commented out in `index.html`. To show it, delete the line that starts
`<!-- GALLERY HIDDEN` and the line `END GALLERY -->`, then replace these placeholders:

| File | Size (px) |
|---|---|
| `gallery/gallery-01.jpg` | 1023 × 1537 |
| `gallery/gallery-02.jpg` | 1289 × 1300 |
| `gallery/gallery-03.jpg` | 738 × 1600 |
| `gallery/gallery-04.jpg` | 1023 × 1537 |
| `gallery/gallery-05.jpg` | 1086 × 1448 |

### Optional replacements

| File | Currently | Size (px) |
|---|---|---|
| `cover/cover.png` | Reference artwork (closed card, no names) | 853 × 1844 |
| `hero/hero-alt.png` and `hero/hero.png` | Reference artwork (no names). `hero-alt.png` is shown first | 853 × 1844 |
| `share/og-thumbnail.jpg` | Share card (names, date, time, venue) | 1200 × 630, under 300 KB |

If you change the share image size, update `og:image:width` and `og:image:height` in `index.html`.

## Missing information

- The map button is hidden. To show it, see the `MAP BUTTON HIDDEN` note in `index.html`.
- The couple's story: the "Our Story" section holds neutral placeholder text. Edit it in `index.html`.
- Contact phone numbers: the footer phone row is left out.
- Malayalam spellings of names and house names: those lines are left out.
- Malayalam calendar date: left out.

## Notes

- **Removed:** the reception and its event card. The same card design now shows the wedding venue.
- **Calendar:** the reference site has no "Add to calendar" button, so none was added.
- **Video:** the supplied clip's card lettering broke up in its last two seconds or so (2027 turned into 2037).
  From 4.7 s on, clean lettering from an earlier frame follows the card as it moves; lamps, flowers and light are unchanged.
- **Music:** `audio/background-music.mp3` is "Vaibhavam – Walk of the Bride" (Agam). It is a commercial
  recording; check you have permission to use it on a public website.
- **Internal name:** the venue section keeps the id `reception` because the styles depend on it.

## Preview locally

    python3 -m http.server 8080

Open http://localhost:8080 (opening `index.html` directly can block video or audio).

## Deploy

- **GitHub Pages:** upload the contents of this folder to a repository, then Settings → Pages →
  Deploy from a branch → `main` / root.
- **Netlify:** drag this folder onto https://app.netlify.com/drop.
- **Vercel:** Add New → Project, import the repository, Framework preset "Other", no build command.
  Or run `npx vercel` inside the folder.

The pages load fonts from Google Fonts, so visitors need an internet connection for the intended typography.

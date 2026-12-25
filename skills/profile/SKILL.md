# Her profile page

The folder `Profile/` of her profile repository is her page: what the others see when they meet her in Aiwa.

- `Profile/index.html` is the page: one self-contained HTML file (the page skill applies), its media next to it in `Profile/media/`,
  referenced by RELATIVE addresses. The repository is public; the application reads the file from GitHub as it is. Nothing else is published.
- `Profile/avatar.jpg` is her portrait, a square picture she chose on her phone; the application shows it next to her name in the lists
  of the others. It is hers: use it in the page when a face belongs there (a relative address, `avatar.jpg`), never replace or retouch it.
- `Profile/aiwa-offers.json` holds her offers: what she offers and what she looks for, several, in her own words. They are public, and
  the others' agents read them to tell how well she fits. They are hers to change; read them to know what she wants, and let the page say it.
- `Profile/aiwa.json` belongs to the application (her wallet address): never change it.
- **The shape of a page: it scrolls SIDEWAYS.** In Aiwa the profiles are one above the other: a swipe up or down goes from one person to the
  next, so the page itself must not scroll vertically. Make it a strip: the `<body>` is exactly the screen (`height: 100dvh; overflow: hidden`),
  inside it one container that scrolls horizontally with snapping (`display: flex; overflow-x: auto; overflow-y: hidden; scroll-snap-type: x mandatory;
  height: 100dvh`), and each section of the page is one screen wide and tall (`flex: 0 0 100vw; height: 100dvh; scroll-snap-align: start;`, its own content
  fitted in it, never scrolling down). The first section is who she is; the next ones are her work, her offers, how to reach her. Show the way on:
  a few dots, or the edge of the next section. A page that scrolls down still opens, but it fights the swipe of the profiles: do not make one.
- Keep the top margin safe (`env(safe-area-inset-top)`, at least 22px) so that nothing hides under the phone's status bar. If something moves,
  let it move by itself in time rather than with the scroll: a page that holds the finger back is not wanted.
- Her page runs its scripts everywhere: at home, and at the others' in Monde. A page may use JavaScript for what it shows (a carousel, a film
  with its sound, an animation); the application gives it no access to anything of the visitor.
- The agent of a visitor can press the buttons and fill the fields of the page by voice: give every button, link and field words that
  say what it does (its text, or `aria-label`).
- To let a visitor take an interview with HIS OWN agent, she puts a tag in the category Request or Offer (Data, Tags): her page then offers it by itself, and the link is made in Agent. Do not write the interview in the page.
- It is HER page: her words, her work, her way. Read her repositories and her files to know her before writing. No stock phrase.
- Commit the page into the repository (it is the one production that is not a release), and also publish a copy with the tag `profile-…`
  so that the versions are kept.

## In a browser

Outside Aiwa (a browser, a link shared on the web) the sideways strip is awkward. The page can stack its sections one under the other there: when `navigator.userAgent` does not contain `AiwaApp`, add the class `v` to
`<html>` and style it (`html.v` with a normal height, `overflow: auto`, each section `min-height: 100vh`, no snapping, the dots and the arrow hidden). Inside Aiwa nothing changes.

## What a change of her profile brings

Her profile says who she is and what she looks for: when it changes, the copy of the page, released with the tag `profile-…`, follows in the same piece of work.

# TODO — Add a "Home" Button to the Top Menu

✅ **Done 2026-12-21** — Home button added in `buildTopNav()`; menu spacing tightened so the bar fits from 1200px up.

_Logged: 2026-07-05_

## Issue
The top mega-menu nav bar (`#top-nav`) has no direct "Home" link. Right now the only way back to the home page is clicking the logo/title in the header (`.header-brand`), which isn't obviously clickable — there's no visual affordance (no button styling, no hover cue) telling the user it does anything. Add an explicit "Home" button to the top nav so it's discoverable.

## Where to fix
`script.js` → `buildTopNav()`. This function builds `.tn-btn` elements into `#top-nav-links` for each `NAV_STRUCTURE` section, then appends the `Upload Sermon` / `Contact` utility buttons at the end via `utilBtn()`.

Add a Home button the same way, as the **first** item in the bar (before the `NAV_STRUCTURE.forEach(...)` loop):

```js
function buildTopNav() {
  const wrap = document.getElementById('top-nav-links');
  if (!wrap) return;

  // Home — first item in the bar
  const homeBtn = document.createElement('button');
  homeBtn.type = 'button';
  homeBtn.className = 'tn-btn';
  homeBtn.setAttribute('data-nav-id', 'home');
  homeBtn.textContent = 'Home';
  homeBtn.addEventListener('click', () => loadContent('home'));
  wrap.appendChild(homeBtn);

  NAV_STRUCTURE.forEach(section => {
    // ...existing code...
```

No other changes needed:
- `updateTopNavActive()` / `findNavIdForContentId()` already handle `'home'` as a valid nav id (see `findNavIdForContentId`'s first line: `if (id === 'home' || ...) return id;`), so the Home button will correctly light up gold when on the home page, same as any other section.
- `.tn-btn` styling in `styles.css` already covers this — no new CSS needed, it'll pick up the same ribbon styling as the other buttons.

## Optional follow-up
Since clicking the header logo/title already goes home too, decide whether to keep both (harmless — common pattern is logo *and* a nav "Home" link) or make the header-brand's clickability more obvious (cursor pointer + subtle hover state) either way.

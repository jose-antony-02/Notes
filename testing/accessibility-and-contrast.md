# Accessibility and colour contrast

> **In one sentence:** accessibility means everyone can use the app, including people with low vision, screen readers or only a keyboard, and colour contrast (how much text stands out from its background) is one of the most common and easiest things to get right.

## In simple terms

Grey text on a dark grey background might look stylish, but outdoors in bright sun, **nobody** can read it, not just people with poor eyesight. Accessible design usually makes things better for **everyone**.

## How it works

**Contrast ratio** compares text and background brightness, from 1:1 (invisible) to 21:1 (black on white).

| Standard (WCAG AA) | Minimum |
|---|---|
| Normal text | **4.5 : 1** |
| Large text (24px+, or bold 19px+) | 3 : 1 |

Other common issues:

- **Buttons need names.** An icon-only button needs an `aria-label` ("Delete Personal"), or a screen reader just says "button".
- **Keyboard reachability.** Everything must work with Tab and Enter, including sideways-scrolling areas.
- **Dialogs** should trap focus, close with Escape (only the top one!), and make the page behind them inert.
- **Never rely on colour alone.** Red/green differences should also show as text or a sign (+/−).

Tools: **axe** (automated checks, which I run inside the end-to-end tests), **Lighthouse** in Chrome DevTools, and [WebAIM's contrast checker](https://webaim.org/resources/contrastchecker/).

## How I used it

- An axe scan on every page of a finance app found **25 faint grey labels**, about 4:1 against the background. Changing one shade lighter took them to about 7:1.
- White text on a **bright red** delete button was 3.6:1. A deeper red brought it to 4.5:1.
- After switching to a light theme, the scan caught a **white-on-light-grey** selected button straight away.
- Found two dialog bugs: both dialogs closed on one Escape press, and two dialogs shared a title.

## Common questions

**Q: Does accessibility matter for a personal app?**
A: Yes. You'll use it in sunlight, tired, or one-handed on a phone. The same fixes help.

**Q: Can automated tools find everything?**
A: No, maybe a third of issues. Try the app with only a keyboard, and with a screen reader (TalkBack on Android).

## Alternatives

- **Lighthouse** (built into Chrome): a quick accessibility score for one page.
- **WAVE**: a browser extension that marks problems on the page.
- **Pa11y**: a command-line checker that can run in CI.
- **Manual checks**: a screen reader (TalkBack on Android) and keyboard-only use. Automated tools only catch part of the problems.

I used axe inside the Playwright tests so every page is checked on every push. See [choosing test tools](choosing-test-tools.md).

## Learn more

- [WCAG quick reference](https://www.w3.org/WAI/WCAG22/quickref/) · [axe](https://www.deque.com/axe/)

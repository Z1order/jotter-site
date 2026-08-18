# Jotter — website

Marketing, support and privacy pages for **Jotter**, a notes app for Apple Watch.
Served by GitHub Pages.

| Page | URL |
|---|---|
| Marketing | <https://z1order.github.io/jotter-site/> |
| Support | <https://z1order.github.io/jotter-site/support/> |
| Privacy policy | <https://z1order.github.io/jotter-site/privacy/> |

The first two are what App Store Connect asks for as the marketing URL and
support URL; the privacy policy URL is required for every app, even one that
collects nothing. A support URL that 404s is a Guideline 1.5 rejection, so these
have to be live before the app is submitted rather than after.

Plain HTML and one stylesheet — no build step. Edit and push, and Pages
redeploys. `.nojekyll` stops GitHub running the files through Jekyll.

This repository contains only the website. The app source lives elsewhere, in a
private repository. Keep the privacy policy here in step with the app if either
changes — in particular, it promises that nothing syncs, which is true only for
as long as `cloudKitDatabase: .none` stays in `JotterStore.makeContainer`.

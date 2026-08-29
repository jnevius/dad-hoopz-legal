# Dad Hoopz — legal pages

The Terms of Service and Privacy Policy, as static HTML. They live here so they are
versioned alongside the app that has to match them, and they are **published from a
separate public repository** — this one is private, and GitHub Pages on a private repo
requires a paid plan.

## Publishing

1. Create a public repo, e.g. `jnevius/dad-hoopz-legal`.
2. Copy the contents of this directory (not the directory itself) into it.
3. Settings → Pages → deploy from `main`, folder `/`.

That yields:

- `https://jnevius.github.io/dad-hoopz-legal/terms/`
- `https://jnevius.github.io/dad-hoopz-legal/privacy/`

The `terms/index.html` layout is deliberate — it gives a clean `/terms` URL without Jekyll
permalinks. `.nojekyll` keeps Pages from running Jekyll at all.

## Then

- Put both URLs in `constants/legal.ts`.
- The Privacy Policy URL also goes in App Store Connect, where it is a required field.

## Keeping them true

These documents describe the app's real behavior, so a change to any of the following is a
change to a published legal document:

- adding an analytics, crash-reporting, or advertising SDK (the Privacy Policy says there
  are none)
- adding `expo-location` or any device GPS (it says location comes only from a typed zip)
- adding a third-party service that receives user data (only Supabase and Mapbox are named)
- changing what account deletion removes (the Privacy Policy enumerates it)

Update the `Last updated` date in the affected page when you do.

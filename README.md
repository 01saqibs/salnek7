# Salnek7 website

The Salnek7 apps portfolio, with a page, privacy policy, terms and account deletion page for each app. It is plain HTML and CSS, so there is nothing to build.

| Path | What it is |
| --- | --- |
| `index.html` | Home page with the list of apps |
| `privacy/`, `terms/` | Policies for this website |
| `404.html` | Shown for a wrong address. Its links start with `/salnek7/`, so change them if you move to your own domain |
| `apps/<app>/` | One folder per app |
| `_template/` | Starting point for a new app (not published) |
| `assets/` | Styles, font and logos |

## Add an app

1. Copy `_template` to `apps/<app>`, for example `apps/my-app`. Use lowercase letters and hyphens, because this becomes the web address.
2. Add `icon.png` (512 × 512) and a `screenshots` folder to it.
3. Replace every placeholder written in CAPITALS, such as `APP_NAME` and `CONTACT_EMAIL`.
4. Follow the comments that say KEEP or DELETE, so that the policies match what the app really does.
5. In `index.html`, copy the app card out of its comment, fill it in, and delete the "first app" line.

To check that no placeholder is left, run `grep -rnE '[A-Z]+_[A-Z_0-9]+' apps`. It should print nothing.

## Publish

In the repository settings, open **Pages**, choose **Deploy from a branch**, and pick `main` and `/ (root)`. On a free GitHub plan the repository must be public first.

The address is then `https://01saqibs.github.io/salnek7/`, and an app's privacy policy is at `https://01saqibs.github.io/salnek7/apps/<app>/privacy/`.

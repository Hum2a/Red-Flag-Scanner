# Support

Red Flag Scanner is maintained by Humza Butt ([@Hum2a](https://github.com/Hum2a)).

## Something is broken

Open a [bug report](https://github.com/Hum2a/Red-Flag-Scanner/issues/new?template=bug_report.yml). Include:

- what you clicked or which endpoint you called
- the error from the browser console or the API terminal
- your Node.js version and whether you are on local dev or a host such as Render

Setup steps live in the [README](README.md#getting-started) and in [docs/development.md](docs/development.md).

## An idea

Open a [feature request](https://github.com/Hum2a/Red-Flag-Scanner/issues/new?template=feature_request.yml). The app does not log into social networks and does not send images to an AI API. Suggestions that need those services will not fit.

## A security issue

Use a [private security advisory](https://github.com/Hum2a/Red-Flag-Scanner/security/advisories/new). Details are in [SECURITY.md](SECURITY.md).

## The roast feels unfair

That is the product. Flags come from image metrics or from a hash of the username, then from a fixed joke list in `server/src/data/red-flags.json`. Nothing is fetched from the account you typed.

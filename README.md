# public-oauth

A static OAuth relay page for the private, home-network-only claude-health app.

Some providers (Oura, Withings) only accept a public HTTPS redirect URI. This page is that URI:
after sign-in, the provider sends the browser here, and `index.html` forwards the browser (with
`code` and `state`) to the app on the home network. The app's address travels inside the OAuth
`state`, and only `/api/sources/<source>/callback` paths are accepted, so the page can't be used
to send anyone elsewhere. It stores nothing, loads nothing else, and sends no data anywhere.

Redirect URI to register: https://tiden-private-org.github.io/public-oauth/

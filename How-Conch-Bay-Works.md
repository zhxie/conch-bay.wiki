This page explains how Conch Bay accesses SplatNet 3 and downloads results as a third-party app.

# Token Generation

Token generation is the first and most important step in logging in to Conch Bay. For background, see the [imink login flow](https://github.com/JoneWang/imink/wiki/imink-API-Documentation#f-api-2022-8-24-update) and the [nxapi f-generation API](https://github.com/samuelthomas2774/nxapi-znca-api/blob/docs/docs/end-user-help.md). Conch Bay follows a similar flow to imink, with a different final step.

Conch Bay first obtains a session token. A session token is valid for 2 years and can only be revoked by changing security settings, such as the password, on the Nintendo Account. The session token is the entry point for the Nintendo Account log-in process.

Using the session token, Conch Bay obtains the web service token, country, and preferred language. The web service token is valid for about 2.5 hours and is the entry point for the Nintendo Switch Online service.

Finally, Conch Bay obtains the bullet token, which is the entry point for SplatNet 3. The bullet token is valid for about 2 hours.

For security reasons, Conch Bay generates a new web service token and bullet token every time the app launches. The session token is not refreshed automatically. If it expires or is revoked, you need to log in again.

Conch Bay uses the [imink f API](https://github.com/imink-app/f-API) and the [nxapi znca API](https://github.com/samuelthomas2774/nxapi-znca-api) for f generation during web service token generation.

## Mudmouth

_This is a deprecated feature._

Conch Bay can also acquire tokens through Mudmouth. Mudmouth is an iOS network diagnostic tool that can securely capture requests and trigger workflows before and after capture.

To acquire a web service token, Conch Bay asks Mudmouth to listen to Nintendo Switch Online traffic through a man-in-the-middle setup. Mudmouth then requests VPN and root certificate permissions to inspect the traffic, and sends the result back to Conch Bay through the provided URL scheme.

# Accessing SplatNet 3

After the required tokens are ready, Conch Bay can access SplatNet 3. It mimics SplatNet 3 behavior, sends structured requests to the server, and reads the necessary data from responses, including friends, results, and gears.

To reduce the risk of account restrictions, Conch Bay limits request rates and adds random delays before sending requests to the server.

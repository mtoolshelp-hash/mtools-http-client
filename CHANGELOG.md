# Changelog

## 0.1.1

- Screenshots on the store page.
- Bug reports now go to GitHub issues.

## 0.1.0

First release.

- Send requests from `.http` / `.rest` files with Send Request buttons or `Ctrl+Alt+R`.
- REST Client and JetBrains syntax: `###` separators, file variables, multi-line query strings, file bodies, form data, multipart, GraphQL, Basic auth.
- Environments from `http-client.env.json`, `http-client.private.env.json` and settings, including REST Client's.
- System variables, `.env` values and values from earlier responses (`{{login.response.body.$.token}}`). A named request that hasn't been sent yet is sent first automatically.
- Response panel with a JSON tree that keeps big numbers exact, headers, the request as sent, and timings.
- Paste curl commands to send them, or copy any request as cURL.
- Import Thunder Client collections and environments.

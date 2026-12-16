# HTTP Client by MTools

Send HTTP requests straight from plain-text `.http` files in VS Code, Cursor, Windsurf and VSCodium.
Your requests live in your repo, next to your code. No account, no cloud, no tracking.

- **Opens the `.http` / `.rest` files you already have.** The syntax is the one REST Client and JetBrains IDEs use, so existing files work as they are.
- **Imports Thunder Client collections and environments** into `.http` files with one command.
- **Readable responses.** Status, time and size at a glance. JSON opens as a collapsible tree. Big numbers keep every digit, and clicking a key copies its JSONPath. Images show as a preview, and binary responses can be saved to a file.
- **Variables and environments.** `@host = ...` in the file, `http-client.env.json`, `.env` files, `{{$guid}}`, `{{$timestamp}}` and more.
- **Chain requests.** Use a token from a login response in the next request: `{{login.response.body.$.token}}`. If the login hasn't been sent yet, it's sent first automatically.
- **cURL both ways.** Paste a curl command from browser DevTools and send it, or copy any request as cURL.

![A .http file next to a GitHub API response shown as a JSON tree](https://raw.githubusercontent.com/mtoolshelp-hash/mtools-http-client/main/images/screenshots/1-json-tree.webp)

## Quick start

1. Create a file ending in `.http` (or run **MTools HTTP: New HTTP Request File**).
2. Write a request:

   ```http
   GET https://api.github.com/repos/microsoft/vscode
   Accept: application/json
   ```

3. Click **▶ Send Request** above it, or press `Ctrl+Alt+R` (`Cmd+Alt+R` on Mac) with the cursor inside it.

### Using REST Client too?

Both extensions open `.http` files, so with both installed you'll see two sets of Send Request buttons and `Ctrl+Alt+R` will run only one of them. Disable REST Client for this workspace (Extensions view → REST Client → Disable (Workspace)) to avoid that. Your files and REST Client environments keep working here.

## Screenshots

**Generated values.** `{{$randomInt}}`, `{{$guid}}` and `{{$datetime}}` are filled in when the request is sent.

![POST request with generated values and the 201 response](https://raw.githubusercontent.com/mtoolshelp-hash/mtools-http-client/main/images/screenshots/2-post-variables.webp)

**Images and redirects.** Image responses show as a preview.

![Image response shown as a preview after one redirect](https://raw.githubusercontent.com/mtoolshelp-hash/mtools-http-client/main/images/screenshots/3-image-preview.webp)

**Timing.** DNS, TCP, TLS, waiting and download times for each request.

![Timing tab with DNS, TCP, TLS, TTFB and download bars](https://raw.githubusercontent.com/mtoolshelp-hash/mtools-http-client/main/images/screenshots/4-timing.webp)

## Writing requests

Separate requests with a line starting with `###`. Headers go right under the request line, and the body comes after a blank line.

```http
@baseUrl = https://api.example.com

### Log in
# @name login
POST {{baseUrl}}/auth/login
Content-Type: application/json

{
  "email": "me@example.com",
  "password": "{{$dotenv API_PASSWORD}}"
}

### Use the token from the login response
GET {{baseUrl}}/me
Authorization: Bearer {{login.response.body.$.token}}

### Long query strings can continue on the next lines
GET {{baseUrl}}/search
    ?q=shoes
    &page=2

### Send a file as the body (<@ also replaces {{variables}} inside it)
POST {{baseUrl}}/import
Content-Type: application/json

< ./data/import.json

### Form data
POST {{baseUrl}}/form
Content-Type: application/x-www-form-urlencoded

name=Jane
&city=Sarajevo

### Basic auth: user:password is encoded for you
GET {{baseUrl}}/admin
Authorization: Basic admin:secret

### GraphQL
POST {{baseUrl}}/graphql
X-Request-Type: GraphQL

query Repo($name: String!) {
  repository(name: $name) { id stars }
}

{ "name": "vscode" }
```

Comments start with `#` or `//`.

### Request settings

Put these as comments just above the request line:

| Line | Effect |
| --- | --- |
| `# @name login` | Names the request so later requests can use its response |
| `# @no-redirect` | Don't follow redirects for this request |
| `# @prompt token Your API token` | Asks for a value before sending (hidden if the name contains pass, secret, token or key) |
| `# @note` | Asks for confirmation before sending (useful for production calls) |

## Variables

| Syntax | Value |
| --- | --- |
| `@name = value` | File variable, usable anywhere in the file |
| `{{name}}` | File, prompt or environment variable |
| `{{$guid}}` | A new UUID |
| `{{$randomInt 1 100}}` | A random whole number from 1 to 99 |
| `{{$timestamp}}`, `{{$timestamp -1 d}}` | Unix time in seconds, optionally shifted (units: y M w d h m s ms) |
| `{{$datetime iso8601}}`, `{{$datetime rfc1123}}`, `{{$datetime "DD.MM.YYYY"}}` | Current UTC time. `$localDatetime` gives local time |
| `{{$processEnv HOME}}` | An environment variable of your system |
| `{{$dotenv API_KEY}}` | A value from the nearest `.env` file |
| `{{login.response.body.$.data.token}}` | JSONPath into the response of the request named `login` (sent first automatically if needed) |
| `{{login.response.headers.X-Request-Id}}` | A header of an earlier named response |

### Environments

Press `Ctrl+Alt+E`, or click the environment name in the status bar, to switch environments. They are read from:

- **`http-client.env.json`** next to your `.http` files or in a parent folder (JetBrains format). Put secrets in `http-client.private.env.json` and add that file to `.gitignore`.

  ```json
  {
    "$shared": { "version": "v1" },
    "dev": { "baseUrl": "http://localhost:3000" },
    "prod": { "baseUrl": "https://api.example.com" }
  }
  ```

- The **`mtoolsHttp.environmentVariables`** setting, in the same format.
- REST Client's **`rest-client.environmentVariables`** setting, so existing projects keep working. Turn this off with `mtoolsHttp.readRestClientSettings`.

## Moving from Thunder Client

Run **MTools HTTP: Import Thunder Client Collection or Environment** and pick your exported `.json` files. Files from a `thunder-tests` folder work too.
Each collection opens as an `.http` file and environments open as `http-client.env.json`. Review them, then save them in your project.

Folders, headers, auth and body types (JSON, text, XML, form, multipart, GraphQL, binary) are converted. Auth set on a collection or folder is copied into each request.

## Settings

| Setting | Default | |
| --- | --- | --- |
| `mtoolsHttp.timeoutInMilliseconds` | `0` | 0 means no timeout |
| `mtoolsHttp.followRedirect` | `true` | Follow up to 10 redirects |
| `mtoolsHttp.rejectUnauthorized` | `true` | Turn off to call local HTTPS servers that use self-signed certificates |
| `mtoolsHttp.defaultHeaders` | `User-Agent: mtools-http-client` | Added to every request unless the request sets the header itself |
| `mtoolsHttp.environmentVariables` | `{ "$shared": {} }` | Environments (see above) |
| `mtoolsHttp.readRestClientSettings` | `true` | Also read REST Client's environments |

## Privacy

The extension sends only the requests you send, directly to the servers you name. It has no telemetry or analytics, needs no account, and makes no background network calls.
Sending requests is turned off in Restricted Mode, because it reads `.env` files and environment variables.

## Support

Bug reports and ideas: [GitHub issues](https://github.com/mtoolshelp-hash/mtools-http-client/issues). Other questions: **mtools.help@gmail.com**

# PPLIO Universal Sync Tester

Creates the signed query string that the PPLIO sync endpoints expect, so you can test them without running the browser extension.

**[Open the tool](https://abelparayil.github.io/PPLIO-API-Request-Creator/)**

<a href="https://abelparayil.github.io/PPLIO-API-Request-Creator/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/screenshot-dark.png">
    <img src="docs/screenshot.png" alt="PPLIO Universal Sync Tester with sample data loaded">
  </picture>
</a>

## Endpoints

| Option | Endpoint | Entry fields |
| --- | --- | --- |
| Domain | `syncData` | Rule GUID, active time, idle time, input frequency, date, time |
| Task | `syncTaskData` | Task ID, time spent, date |
| Project | `syncProjectData` | Project ID, team ID (optional), time spent, date, time |

## How to use it

1. Choose an endpoint. Switching endpoint clears the queue.
2. Fill in an entry and select **Add to queue**. Repeat for as many entries as you need.
3. Enter the secret key (WebExtPSK) and select **Generate URL params**.
4. Copy the query string and append it to your `POST` request. Leave the request body empty.

To see how it works first, select **Load sample**.

## How the request is signed

1. The queue is turned into a JSON array and encoded as Base64.
2. The Base64 text is signed with HMAC-SHA256 using the secret key.
3. Both are URL-encoded into `?payload=<base64>&hash=<hex>`.

For domain entries, `ActiveTimeInSeconds` is sent as active plus idle time, matching the extension.

## Privacy

Everything runs in your browser. What you paste or type is never sent to a server.

## Run it locally

The whole tool is one file with no build step. Download `index.html` and open it in a current version of Chrome, Edge, Firefox or Safari. It only goes online to load its fonts, and falls back to system fonts without a connection.

## Related tools

- [SQL Statistics Parser](https://github.com/abelparayil/MSSQL-Statistics-Aggregator): add up CPU time, elapsed time and logical reads from SQL Server STATISTICS output
- [API Payload Decoder & Verifier](https://github.com/abelparayil/PPLIO-API-Payload-Decoder-Verifier): decode a Base64 API payload and verify its HMAC-SHA256 hash
- [Encrypted Storage Data Decryptor](https://github.com/abelparayil/PPLIO-Encrypted-Storage-Data-Decryptor): decrypt AES-GCM strings from browser local storage into readable JSON

## License

This project is licensed under the [MIT License](LICENSE).

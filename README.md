# ID Chat
Messaging with no phone number or email. Needs Node.js 18+. No packages to install.

## Run
    node server.js
Open http://localhost:3000. To test two users, use a normal window and a private window.

## Put it online
Use any Node host that gives you HTTPS and a **persistent disk**.
- Start command: `node server.js`
- `PORT`: usually set by the host
- `DATA_FILE`: a path on the persistent disk, e.g. /data/data.json (otherwise accounts can be lost on restart)
- `TRUST_PROXY=1`: only if the host puts a proxy in front of the app

## Limits of this version
- Not end-to-end encrypted: whoever runs the server can read messages. HTTPS only protects them in transit.
- Lost secret key = lost account.
- Data is one JSON file: fine for a small group, move to a database to grow.
- Text only; one server instance only.
- Before opening to the public, add abuse reporting and account/message deletion.

# Web Database Editor

An educational browser interface for working with PostgreSQL tables and MongoDB collections, implemented with Node.js and Express.

## Features

- Connect to or create a development database.
- Browse PostgreSQL tables and MongoDB collections.
- Add, update and delete records through HTTP endpoints.
- A plain HTML/CSS/JavaScript client served by Express.

## Run locally

Have PostgreSQL, MongoDB and a Node.js version compatible with Express 5 available. Create a root `.env`:

```dotenv
DB_HOST=localhost
DB_PORT=5432
DB_USER=postgres
DB_PASSWORD=replace-with-a-local-password
MN_HOST=localhost
MN_PORT=27017
```

```sh
npm install
node server.js
```

Open `http://localhost:3000`. The application uses the `pg` and `mongoose` libraries directly; installing command-line database shells is not required by the server code.

## Structure

`postgres.js` and `mongo.js` expose database routes; `server.js` serves the API and `client/` interface.

## Scope and data safety

The API can modify or delete database contents and does not implement an authentication layer. Use disposable local databases and keep the service off public networks. The repository currently tracks `node_modules`; reinstall from the package manifest rather than treating those committed dependencies as a maintained distribution.

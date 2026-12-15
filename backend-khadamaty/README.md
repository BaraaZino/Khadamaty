# Khadamaty API

The Express API connects to the `khadamatyDB` database in MongoDB. It serves separate route groups for customers, providers, and administrators.

## Configure and start

Copy the example environment file from this directory.

```sh
cp .env.example .env
```

Update `.env` for your environment, then run the API.

```sh
npm ci
npm start
```

| Variable | Purpose |
| --- | --- |
| `MONGODB_URI` | Connection URI for your MongoDB instance. The example uses a local instance. |
| `EMAIL_USER` | Gmail address that sends sign-up verification codes. |
| `EMAIL_PASS` | App password for the sending account. |
| `PORT` | Optional HTTP port. Defaults to `8000`. |

Browse [Swagger UI](http://localhost:8000/api-docs/) for route details or open [the root endpoint](http://localhost:8000/) to check that the HTTP server is running.

The optional `seed.js` script replaces existing customers, providers, and services with sample data. Run `node seed.js` only against a disposable local database.

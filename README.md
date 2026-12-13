# ZAT Website API

Express and MongoDB back end for the [ZAT scholarship website](https://github.com/Alrasheed-Adil/ZAT-Website) ([live demo](https://zat-website.vercel.app)).

## Endpoints

| Resource | Routes |
|---|---|
| `/api/scholars` (applications) | `POST /`, `GET /`, `GET /:id`, `PUT /:id`, `PATCH /:id/status`, `DELETE /:id` |
| `/api/support` (support requests) | `POST /`, `GET /`, `GET /:id`, `PATCH /:id/status`, `DELETE /:id` |

## Tech stack

Node.js, Express, MongoDB with Mongoose.

## Run locally

Create a `.env` file:

```
MONGO_URI=your-mongodb-connection-string
PORT=5000
```

```bash
npm install
node server.js
```

# UFC Hub

A full-stack web app for browsing UFC events, division rankings and fighter profiles. Event, ranking and fighter data is scraped from [ufc.com](https://www.ufc.com), stored in MongoDB and served through a REST API.

> Unofficial fan project. Not affiliated with or endorsed by the UFC.

## Features

- **Events**: upcoming and past events with main-event fighters, plus event detail pages with the full fight card
- **Rankings**: current rankings for every division
- **Fighters**: searchable fighter list and detailed profiles
- **Favorites**: save fighters with a personal note (JWT-authenticated)
- **Security**: Helmet, CORS allowlist, strict CSP and security headers on the frontend
- **API docs**: Swagger UI at `/api-docs`

## Tech Stack

| Layer    | Technologies                                                   |
| -------- | -------------------------------------------------------------- |
| Frontend | React 19, TypeScript, Vite, React Router 7, Tailwind CSS, Axios |
| Backend  | Node.js, Express 5, TypeScript, Mongoose, Cheerio              |
| Database | MongoDB                                                        |
| Auth     | JWT, bcrypt                                                    |

## Project Structure

```
ufc_website/
├── client/            # React app (pages, components, api, context)
└── server/
    └── src/
        ├── config/        # env, db, swagger
        ├── controllers/   # request handlers
        ├── middleware/    # auth
        ├── models/        # Mongoose schemas
        ├── routes/        # Express routes
        └── services/      # UFC scraping (events, event details, rankings)
```

## Getting Started

**Requirements:** Node.js 18+ and a MongoDB instance (local or Atlas).

```bash
git clone <repo-url>
cd ufc_website
```

**Server** (`server/.env`):

```env
PORT=5050
MONGODB_URI=mongodb://localhost:27017/ufc_fighters
CLIENT_URL=http://localhost:5173
JWT_SECRET=change-me
DISABLE_UFC_SCRAPING=false   # set to true in production to disable scraping
```

```bash
cd server
npm install
npm run dev        # http://localhost:5050
```

**Client** (`client/.env`, optional, defaults to `http://localhost:5050`):

```env
VITE_API_BASE_URL=http://localhost:5050
```

```bash
cd client
npm install
npm run dev        # http://localhost:5173
```

## Scripts

| Location | Command                       | Description                  |
| -------- | ----------------------------- | ---------------------------- |
| client   | `npm run dev` / `build` / `lint` | Dev server, production build, lint |
| server   | `npm run dev`                 | Dev server with auto-reload  |
| server   | `npm run build` / `start`     | Compile TypeScript and run   |

## API Overview

Base path: `/api`. Full interactive docs at `/api-docs`.

| Resource  | Endpoints                                                                                  |
| --------- | ------------------------------------------------------------------------------------------ |
| Auth      | `POST /auth/register`, `POST /auth/login`, `POST /auth/check-email`                        |
| Fighters  | `GET /fighters`, `GET /fighters/:externalId`, `POST /fighters/sync`, `PUT/PATCH/DELETE /fighters/:externalId` |
| Events    | `GET /ufc/events/upcoming`, `GET /ufc/events/past`, `GET /ufc/events/:ufcId`, `POST /ufc/events/refresh` |
| Rankings  | `GET /ufc/rankings`, `GET /ufc/rankings/:divisionName`, `POST /ufc/rankings/refresh`       |
| Favorites | `GET /favorites`, `POST /favorites`, `PATCH/DELETE /favorites/:externalId`                 |
| Health    | `GET /api/health`                                                                          |

## Deployment

- **Frontend:** Cloudflare Pages (security headers in `client/public/_headers`)
- **Backend:** Render

## License

Released for educational and portfolio purposes.

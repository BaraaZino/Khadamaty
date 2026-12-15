# Khadamaty

Khadamaty is a home-services marketplace built for KFUPM’s SWE363 course. Customers can browse services, save listings, and track bookings. Providers can publish listings and manage incoming requests. Administrators can review provider applications and manage user accounts.

| Directory | Stack and responsibilities |
| --- | --- |
| [`frontend/`](frontend/) | React, React Router, Vite, and Ionicons. Contains the public site, sign-up flows, and role-specific dashboards. |
| [`backend-khadamaty/`](backend-khadamaty/) | Express, MongoDB, and Mongoose. Handles account verification, service listings, bookings, and provider approvals. |

The provider reviews page uses sample data for reviews and replies.

## Run locally

You’ll need Node.js 22.12 or newer, npm, and a MongoDB instance. The email verification flow also requires a Gmail account with an app password.

Clone the repository and create the API environment file.

```sh
git clone https://github.com/BaraaZino/SWE363-Project.git
cd SWE363-Project
cp backend-khadamaty/.env.example backend-khadamaty/.env
```

Update the environment file for your MongoDB instance and email account, then start the API.

```sh
npm --prefix backend-khadamaty ci
npm --prefix backend-khadamaty start
```

The default API port is `8000`. See the [backend setup guide](backend-khadamaty/README.md) for environment variables and API documentation.

From the repository root, start Vite in another terminal.

```sh
npm --prefix frontend ci
npm --prefix frontend run dev
```

Open [http://localhost:3000](http://localhost:3000). The dev server uses the local API at `http://localhost:8000`. Set `VITE_API_BASE_URL` in `frontend/.env.local` to use a different API endpoint. Production builds default to the project's hosted API and accept the same override at build time.

## Build the frontend

```sh
npm --prefix frontend run build
npm --prefix frontend run preview
```

Vite writes the production bundle to `frontend/dist/`.

## Credits

Created by the Khadamaty development team for SWE363 at King Fahd University of Petroleum and Minerals.

# CampusConnect · Sai University Campus Lost & Found

CampusConnect lets students browse, report and recover items lost on campus.

## Run locally

Install Node.js 24 and run from this folder.

```sh
npm ci
npm start
```

Open http://localhost:5056. Local demo data persists in `data/campusconnect.json`. For stable sessions across restarts, copy `.env.example` to `.env` and set a private `JWT_SECRET`. Local data is intended for a single Node process.

## Demo workflow

1. Browse the example reports and filter by Lost, Found or category.
2. Create an account and publish a found item. Add a non-sensitive photo if appropriate.
3. Sign in with a second account and send a claim explaining how to identify that item.
4. Return to the reporter’s account, open **My activity** and review the claim. Accepting a claim resolves the public report. The claimant can see their decision in **My activity**.

Example reports are labeled in their detail view and cannot receive claims. Set `DEMO_REPORTS=false` before starting with a fresh database to omit them.

## MongoDB Atlas and Render

Use an isolated Atlas project and database for CampusConnect. Set the database name in the connection URI and grant the application database user read/write access to that database. Configure Atlas network access for the Render service.

Push this source directory to the repository intended for CampusConnect. Keep `.env`, `data/` and `node_modules/` out of the repository. Render can deploy the supplied `render.yaml` as a Blueprint. Set the Atlas URI as the private `MONGODB_URI` value during setup. Render generates `JWT_SECRET`. A manual web service uses `npm ci --omit=dev`, `npm start`, Node 24, `NODE_ENV=production`, and the health path `/api/health`.

After deployment, open `/api/health` and verify `"storage":"mongodb"`. Then test the public page and complete a claim with test accounts.

## API testing

Import `postman/CampusConnect.postman_collection.json` into Postman. Keep the local `baseUrl` or set it to your test service URL followed by `/api`. Run the entire collection in order on a test database because it creates two accounts and two reports.

The browser uses a signed, HTTP-only session cookie. The collection sets `X-Client: postman` when it needs a bearer token for switching between test accounts. Report ownership is checked server-side.

| Method | Route | Purpose |
| --- | --- | --- |
| GET | `/api/health` | Confirm the application and storage mode |
| POST | `/api/auth/register` | Create an account |
| POST | `/api/auth/login` | Start a session |
| GET | `/api/auth/me` | Read your own profile |
| POST | `/api/auth/logout` | End the browser session |
| GET | `/api/items` | Browse, search and filter reports |
| GET | `/api/items/:id` | Read a public report |
| GET | `/api/items/:id/photo` | Read an uploaded report photo |
| GET | `/api/items/mine` | View your reports and claims |
| POST | `/api/items` | Publish a lost or found item |
| PATCH | `/api/items/:id/status` | Resolve your own report |
| POST | `/api/items/:id/claims` | Send a claim on an open found report |
| PATCH | `/api/items/:id/claims/:claimId` | Accept or decline a claim on your report |

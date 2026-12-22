# Eventora

Eventora is a MERN application for discovering events and managing registrations. Attendees can search by title, check the price and available seats, and request a booking using an emailed one-time password (OTP). Organizers review requests and record payment status from an admin dashboard.

**A verified request is still pending.** The server reserves a seat when an admin approves the booking. Cancelling a confirmed booking releases the seat.</br>

https://github.com/user-attachments/assets/cc4d7882-6344-42d9-8e4f-76591f0110f5




## Features

- **Visitors** can browse free and paid events and view dates, locations, descriptions and ticket prices in rupees.
- **Attendees** can verify their email, sign in, request a booking, track its status and cancel it.
- **Admins** can create and delete events, review all bookings, approve or reject requests, and track pending requests and revenue from confirmed paid bookings. The API also supports editing events.

## Architecture

| Layer | Implementation | Responsibility |
| --- | --- | --- |
| [Client](client/src) | React, Vite, React Router, Tailwind CSS | Pages, dashboards and authentication state |
| [HTTP client](client/src/utils/axios.js) | Axios | Sends requests to the API and attaches the stored JWT as a bearer token |
| [API](server/routes) | Node.js, Express, JWT, bcryptjs | Routes requests, checks roles and handles password authentication |
| [Data](server/models) | MongoDB, Mongoose | Stores users, events, bookings and OTPs |
| [Email](server/utils/email.js) | Nodemailer, Gmail | Delivers verification codes and booking notifications |

The Express server exposes `/api/auth`, `/api/events` and `/api/bookings`. [Controllers](server/controllers) apply the booking rules. Account verification and booking verification use separate OTPs.

## Run locally

Use Node.js 22 or 24 with npm, a running MongoDB instance or Atlas database, and a Gmail account with an app password for OTP delivery.

### 1. Install dependencies

```sh
git clone https://github.com/rishi-pardeshii/eventora.git
cd eventora
npm install
npm run setup
```

The first install adds the root process runner. The setup script installs the server and client dependencies.

### 2. Configure the server

Copy [server/.env.example](server/.env.example) to `server/.env`. Replace the example values with your own settings.

```dotenv
MONGO_URI=mongodb://127.0.0.1:27017/eventora_demo
JWT_SECRET=replace_with_a_random_secret
EMAIL_USER=your_address@gmail.com
EMAIL_PASS=your_gmail_app_password
PORT=5000
```

Generate a local JWT secret with `node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"`. Keep the completed environment file private.

### 3. Load demo data (optional)

> [!WARNING]
> The [seed script](server/seed.js) deletes all users, events and bookings in the configured database before inserting sample data. Use a disposable database for the demo.

```sh
npm run seed --prefix server
```

The seed creates six events and randomized bookings. The local demo accounts are `admin@eventora.com` and `user@eventora.com`, both with password `password123`. Use an inbox you control for new bookings because the booking code goes to the signed-in account.

### 4. Start both services

```sh
npm run dev
```

Open the URL printed by Vite, typically [localhost:5173](http://localhost:5173). Check [the events API](http://localhost:5000/api/events) for a JSON array. An empty database returns `[]`.

## Short demo

After seeding, open [this search for Neon Nights](http://localhost:5000/api/events?search=Neon) to see the festival record. The same search in the app shows **Neon Nights EDM Festival** at **₹1,500**.

1. Register with your email and enter the account verification code.
2. Open the festival, select **Confirm Registration**, then enter the new booking code and select **Verify OTP & Confirm**. Your dashboard should show **pending**.
3. In a private browser window, sign in as the seeded admin. Find the request and select **Approve as Paid** to simulate a recorded payment.
4. Refresh the attendee dashboard. The booking should now be **confirmed** and **paid**. Cancel it and reload the event to see the seat become available again.

## Testing

Import [Eventora_Postman_Collection.json](Eventora_Postman_Collection.json) into Postman and select a local environment. The collection scripts save `token`, `event_id` and `booking_id` after the corresponding successful requests. Replace sample OTPs with fresh codes. For an existing event, set `event_id` to its `_id`. Log in again when switching roles to replace the active token.

| Manual check | Expected result |
| --- | --- |
| Search for `neon` after seeding | The title matches regardless of case |
| Call `GET /api/bookings/my` without a token | HTTP 401 |
| Create an event with an attendee token | HTTP 403 |
| Submit an incorrect booking OTP | HTTP 400 and no booking created |
| Request the same event again with a fresh OTP while pending | HTTP 400 with `Already booked or pending` |
| Approve a pending booking, then cancel it | Available seats decrease by one and return to the original count |

Run `npm run build --prefix client` to check the frontend production build. The repository has no automated test suite.

## Known limitations

- Admins record payment status manually. Eventora does not process payments through a gateway.
- The event page temporarily subtracts a seat when a request is submitted. The database count changes only on approval, so refreshing a pending request can change the displayed count.
- Email verification depends on working Gmail credentials. Check the server logs if a code does not arrive.
- The client uses a fixed API URL of `http://localhost:5000/api`. Update [the Axios configuration](client/src/utils/axios.js) if the API host or port changes.

## Code0 usage experience

I used Code0 during development in three ways.

1. **Debugging** — I used Code0 to help identify and fix bugs as I worked on Eventora.
2. **Generating demo data** — I used Code0 to generate [server/seed.js](server/seed.js). The script creates users, events and bookings so I can demonstrate both dashboards without entering each record by hand.
3. **Writing repetitive code** — When several parts of the app followed the same pattern, I used Code0 to generate the repeated code and reduce manual typing.

# WTWR (What To Wear?) — Backend API

RESTful backend service for the **WTWR (What To Wear?)** application built with **Node.js**, **Express**, and **MongoDB / Mongoose**. Handles user authentication, request schema validation, rate limiting, structured logging, and owner-scoped wardrobe CRUD operations.

**[Frontend Repo →](https://github.com/halilaybarr/se_project_wtwr_halil)** · **[Portfolio / SE Playground →](https://integration-demo-dun.vercel.app/)**

---

## Features

- **Authentication & Authorization:** `bcrypt` password hashing, JWT Bearer auth middleware, and ownership checks preventing users from deleting another user's items (`403`).
- **Validation & Security:** `celebrate` / Joi request validation, `validator` URL checks, CORS allowlist, and `express-rate-limit` protection.
- **Observability & Error Handling:** Structured request/error logging via `winston` & `express-winston`, custom HTTP error classes, and centralized error-handling middleware.

---

## API Endpoints

| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/signup` | Public | Register a new user |
| `POST` | `/signin` | Public | Authenticate and receive a JWT |
| `GET` | `/items` | Public | List all clothing items |
| `GET` | `/users/me` | Bearer JWT | Get current authenticated user profile |
| `PATCH` | `/users/me` | Bearer JWT | Update current user's name and avatar |
| `POST` | `/items` | Bearer JWT | Create a new clothing item |
| `DELETE` | `/items/:itemId` | Bearer JWT | Delete a clothing item owned by the current user |
| `PUT` | `/items/:itemId/likes` | Bearer JWT | Like a clothing item |
| `DELETE` | `/items/:itemId/likes` | Bearer JWT | Remove like from a clothing item |

---

## Tech Stack

- **Runtime & Framework:** Node.js, Express
- **Database:** MongoDB, Mongoose
- **Security & Validation:** `bcrypt`, `jsonwebtoken`, `celebrate`, `validator`, `cors`, `express-rate-limit`
- **Logging & Quality:** `winston`, `express-winston`, ESLint (`airbnb-base`), Prettier

---

## Running Locally

Requires **Node.js 18+** and a running local **MongoDB** instance (`mongodb://127.0.0.1:27017/wtwr_db`).

```bash
git clone https://github.com/halilaybarr/se_project_express.git
cd se_project_express
npm install

# Development (hot reload)
npm run dev

# Production
npm start
```

### Scripts

| Command | Description |
| :--- | :--- |
| `npm start` | Launch Express server (`node app.js`) |
| `npm run dev` | Start server with `nodemon` auto-reload |
| `npm run lint` | Run ESLint across the codebase |

---

## Author

**Halil Aybar** — Solutions Engineer & Full-Stack Developer  
[SE Playground](https://integration-demo-dun.vercel.app/) · [Resume](https://integration-demo-dun.vercel.app/resume) · [LinkedIn](https://www.linkedin.com/in/halil-aybar) · [GitHub](https://github.com/halilaybarr)

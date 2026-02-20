# InventoryHub Session API

Inventory and orders REST API with **session-based authentication** and role-based access control. Built with Node.js, Express, and MongoDB.

## Stack

- Node.js, Express.js (v5)
- MongoDB + Mongoose
- express-session for auth
- bcrypt for hashing
- Role-based access (user/admin)
- dotenv for config

## Setup

1. `npm install`
2. Copy `.env` and set `MONGO_URI`, `SESSION_SECRET`, `PORT`
3. `npm start` (or `npm run dev`)

## API Endpoints

### Auth

| Method | Endpoint         | Description                                    |
| ------ | ---------------- | ---------------------------------------------- |
| POST   | `/auth/register` | Create user `{ name, email, password, role? }` |
| POST   | `/auth/login`    | Login (creates session)                        |
| POST   | `/auth/logout`   | Logout (destroys session)                      |
| GET    | `/auth/me`       | Get current user                               |

### Products (Protected)

| Method | Endpoint        | Access | Description                                               |
| ------ | --------------- | ------ | --------------------------------------------------------- |
| GET    | `/products`     | User   | List products (filters: `category`, `q`, `page`, `limit`) |
| POST   | `/products`     | Admin  | Create product                                            |
| PATCH  | `/products/:id` | Admin  | Update product                                            |
| DELETE | `/products/:id` | Admin  | Delete product                                            |

### Orders (Protected)

| Method | Endpoint      | Description                                       |
| ------ | ------------- | ------------------------------------------------- |
| GET    | `/orders`     | List user's orders                                |
| POST   | `/orders`     | Create order `{ items: [{ product, quantity }] }` |
| GET    | `/orders/:id` | Get single order                                  |

## Security & Architecture: Session-Based (Stateful)

This API uses a stateful, session-based authentication model.

- **How it Works:** Upon successful login, the server creates a session record and stores it. The client receives a cookie containing a unique Session ID. The browser automatically sends this cookie with every subsequent request, allowing the server to identify the user.

- **Strengths:**
  - **Guaranteed Logout:** Invalidating a session is as simple as destroying the record on the server.
  - **Centralized Control:** Administrator can forcefully invalidate any user's session at any time.
  - **Opaque Token:** The client only holds a meaningless Session ID, not a token containing user data.

- **Primary Vulnerability: Cross-Site Request Forgery (CSRF)**
  - **Attack:** An attacker tricks a logged-in user into visiting a malicious website. This site contains a hidden form that automatically sends a request to this API (e.g., to delete a product). Because the user's browser automatically attaches the session cookie, the server processes the malicious request as if it were legitimate.
  - **Resolution:** Implement anti-CSRF tokens. The server generates a unique token for each session and requires it to be sent back in a custom header or form field with any state-changing request. This prevents attackers from forging requests, as they cannot guess the token.

## Example Usage

```bash
# Register admin
curl -X POST http://localhost:5000/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name":"Admin","email":"admin@example.com","password":"secret123","role":"admin"}'

# Login (save cookies)
curl -X POST http://localhost:5000/auth/login \
  -H "Content-Type: application/json" \
  -c cookies.txt \
  -d '{"email":"admin@example.com","password":"secret123"}'

# Create product (admin)
curl -X POST http://localhost:5000/products \
  -H "Content-Type: application/json" \
  -b cookies.txt \
  -d '{"name":"Widget","sku":"WGT-001","price":29.99,"stock":100}'

# List products
curl http://localhost:5000/products -b cookies.txt

# Create order
curl -X POST http://localhost:5000/orders \
  -H "Content-Type: application/json" \
  -b cookies.txt \
  -d '{"items":[{"product":"PRODUCT_ID","quantity":2}]}'

# Logout
curl -X POST http://localhost:5000/auth/logout -b cookies.txt
```

## Features

- **Session-based auth**: Server-side session storage
- **Role-based access**: Admin-only product management
- **Stock validation**: Orders fail if insufficient stock
- **Automatic stock deduction**: Stock decremented on order creation
- **Pagination**: All list endpoints support `page` and `limit`

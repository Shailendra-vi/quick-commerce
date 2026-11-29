# Quick Commerce

A quick-commerce ordering and delivery tracking app. Customers place orders, delivery partners accept and deliver them, and both sides see status changes live over WebSockets. It also suggests products based on what a customer has bought before, using an LLM.

## Features

- **Two roles:** customers and delivery partners, each with their own screens
- **Order lifecycle:** Pending → Accepted → Out for Delivery → Delivered
- **Live updates:** a custom Node server runs Socket.IO next to Next.js, and each user joins their own room so status changes reach them instantly
- **Order history** for customers
- **Product recommendations** from past purchase categories, using Google Gemini or a local Ollama model (switch with one env variable)
- **JWT auth** with access and refresh tokens, and bcrypt password hashing

## Tech stack

Next.js (App Router, API routes) · TypeScript · MongoDB + Mongoose · Socket.IO · Material UI · JWT · Gemini / Ollama

## Project structure

```
app/api/auth        register, login, refresh, me
app/api/orders      create, list, pending, status updates, history
app/api/products    product catalogue
app/api/recommend   LLM-based recommendations
components/         Customer and Delivery views
lib/socket.js       Socket.IO server setup
models/             User, Product, Order schemas
server.js           custom server: Next.js + Socket.IO on one port
```

## Getting started

Requirements: Node.js 18+ and a MongoDB database.

```bash
git clone https://github.com/Shailendra-vi/quick-commerce.git
cd quick-commerce
npm install
cp .env.example .env.local   # then fill in the values
npm run dev                  # http://localhost:3000
```

| Variable | What it's for |
|---|---|
| `MONGODB_URI` | MongoDB connection string |
| `JWT_SECRET`, `REFRESH_SECRET` | signing access and refresh tokens |
| `MODEL` | `gemini` or `ollama` |
| `GEMINI_API_KEY` | needed when `MODEL=gemini` |
| `OLLAMA_MODEL` | e.g. `deepseek-r1:latest`, when `MODEL=ollama` |

Sign up at `/signup` as a customer or a delivery partner, then sign in at `/signin`.

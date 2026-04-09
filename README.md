# Backend Ledger API

A highly robust, double-entry financial ledger API built with Node.js and MongoDB. This project is engineered with an ACID-compliant design to ensure financial transactions are processed securely and reliably, preventing issues like race conditions or lost balances.

## 🚀 Key Features

*   **Double-Entry Immutable Ledgers:** Uses Mongoose hooks to physically prevent modification or deletion of ledger entries once they are written.
*   **Dynamic Event-Sourced Balances:** Balances are not stored as static numbers. They are dynamically calculated in real-time from the immutable ledger using MongoDB Aggregation Pipelines to prevent desynchronization.
*   **ACID-Compliant Transactions:** Implements MongoDB Distributed Transactions (`session.startTransaction()`) during money transfers. If a system failure occurs mid-transfer, the entire transaction is atomically rolled back, ensuring money is never duplicated or lost.
*   **Idempotency Keys:** Safely handles duplicate API requests (e.g., if a user accidentally double-clicks a "Send Money" button) without processing the transaction twice.
*   **Automated Email Notifications:** Integrates with Nodemailer & OAuth2 to automatically dispatch transaction success/failure and registration emails.

## 🛠️ Technology Stack

*   **Runtime:** Node.js
*   **Framework:** Express.js
*   **Database:** MongoDB (Mongoose)
*   **Authentication:** JSON Web Tokens (JWT) & bcryptjs
*   **Email Engine:** Nodemailer (OAuth2 via Gmail)

## 📌 Getting Started

### 1. Variables Setup
Clone the repository and create a `.env` file referencing the structure of `.env.example`:

```env
PORT=3000
FRONTEND_URL=your-frontend-url

MONGO_URI=mongodb+srv://...
JWT_SECRET=your_secure_random_string

EMAIL_USER=your_email@gmail.com
CLIENT_ID=your_oauth_client_id
CLIENT_SECRET=your_oauth_secret
REFRESH_TOKEN=your_oauth_token
```

### 2. Local Development
Install dependencies and run the development server:
```bash
npm install
npm run dev
```

The API will be available at `http://localhost:3000`

## 🧠 Database Schema Architecture

*   **Users:** Securely authenticated profiles.
*   **Accounts:** Container for funds (Statuses: `ACTIVE`, `FROZEN`, `CLOSED`).
*   **Transactions:** The high-level intent to move money (Statuses: `PENDING`, `COMPLETED`, `FAILED`).
*   **Ledgers:** The unchangeable debit/credit records backing every transaction.

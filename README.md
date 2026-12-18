# 🚀 Scalable Task Management API System

### Multi-Tenant SaaS Backend with RBAC, JWT Authentication and Stripe Payments

Scalable Task Management API System is a RESTful backend for managing companies, users, projects, tasks and comments in a multi-tenant environment. Each company subscribes to a plan through **Stripe Checkout**, and the plan controls how many users and projects the company can create and how long its access lasts.

Built with **Node.js, Express.js, MongoDB (Mongoose), JWT and Stripe**, the API uses a modular architecture with separate routes, controllers, services and models for every feature.

> Originally developed during my Node.js Development Internship at **Webito Infotech**.

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Tech Stack](#️-tech-stack)
- [Roles and Permissions](#-roles-and-permissions)
- [Project Structure](#-project-structure)
- [Installation](#️-installation)
- [Environment Variables](#-environment-variables)
- [API Endpoints](#-api-endpoints)
- [How Subscriptions Work](#-how-subscriptions-work)
- [Future Improvements](#-future-improvements)
- [License](#-license)
- [Author](#-author)

---

## 📖 Overview

Most task management tools serve many organizations from one system. This project models that setup:

- A **super-admin** creates plans and companies.
- A company **pays for a plan** through Stripe and is activated after payment.
- Each company's **admins** create users and projects within the plan limits.
- **Users** work only on the projects and tasks assigned to them.

Company data is separated by `company_id`, and every request is checked against the user's role and the company's subscription status.

---

## ✨ Features

- 🔐 **JWT authentication** with bcrypt password hashing and 1-day token expiry
- 🛡️ **Role-based access control (RBAC)** for `super-admin`, `admin` and `user`
- 🏢 **Multi-tenant design** with company-scoped users and projects
- 💳 **Stripe Checkout** integration for plan payments
- 🔔 **Signature-verified Stripe webhooks** that activate a company after payment
- 📦 **Subscription plans** with user limits, project limits and price
- ⏳ **Plan expiry enforcement** in the authentication middleware
- 📁 **Project management** with pagination and soft delete
- 👥 **User management** with pagination, soft delete and plan-based user limits
- ✅ **Task workflow** with auto-generated task IDs (for example `PROJ-01`), seven task statuses and role-based update rules
- 🕒 **Activity logs** that record task status changes
- 💬 **Task comments** with owner/admin delete protection
- 📧 **Nodemailer** onboarding emails for new users
- ✔️ **Joi** request validation
- ⚠️ **Centralized error handling** with a consistent JSON response format

---

## 🛠️ Tech Stack

| Component | Technology |
|---|---|
| Runtime | Node.js |
| Framework | Express.js |
| Database | MongoDB with Mongoose |
| Authentication | JSON Web Tokens (JWT), bcryptjs |
| Payments | Stripe (Checkout and Webhooks) |
| Validation | Joi |
| Email | Nodemailer |
| API Testing | Postman |
| Dev Tools | Nodemon, Git, GitHub |

---

## 👤 Roles and Permissions

| Role | What they can do |
|---|---|
| **Super Admin** | Manage plans and companies. Can also create and list users. |
| **Admin** | Create and list users, create and list projects, delete users, create and delete tasks, and update any task field. |
| **User** | View assigned projects, work on assigned tasks (status updates only), and comment on tasks. |

Comments can be deleted by their author or by an admin.

---

## 📂 Project Structure

```
task-management-system/
│
├── src/
│   ├── config/
│   │   ├── db.js                 # MongoDB connection
│   │   └── stripe.js             # Stripe client
│   │
│   ├── middlewares/
│   │   ├── auth.middleware.js    # JWT check + company expiry check
│   │   ├── rbac.middleware.js    # Role-based authorization
│   │   └── error.middleware.js   # Centralized error handler
│   │
│   ├── modules/
│   │   ├── auth/                 # Register super admin, login
│   │   ├── company/              # Company CRUD
│   │   ├── plan/                 # Subscription plan CRUD
│   │   ├── user/                 # User management
│   │   ├── project/              # Project management
│   │   ├── task/                 # Task logic
│   │   ├── comment/              # Task comments
│   │   ├── activity/             # Task status activity logs
│   │   ├── payment/              # Stripe Checkout sessions
│   │   └── webhook/              # Stripe webhook handler
│   │
│   ├── utils/
│   │   ├── constants.js          # Task statuses
│   │   ├── mailer.js             # Nodemailer setup
│   │   ├── response.js           # Response helpers
│   │   └── taskIdGenerator.js    # Task ID generator
│   │
│   ├── validations/              # Joi schemas
│   └── server.js                 # App entry point
│
├── package.json
└── README.md
```

Each module follows the same pattern: `routes → controller → service → model`.

---

## ⚙️ Installation

**1. Clone the repository**

```bash
git clone https://github.com/Jainishd24/Scalable-Task-Management-API-System.git
```

**2. Move into the project**

```bash
cd Scalable-Task-Management-API-System
```

**3. Install dependencies**

```bash
npm install
```

**4. Create a `.env` file** (see the next section)

**5. Run the server**

```bash
# development (auto-restart)
npm run dev

# production
npm start
```

The API runs at `http://localhost:5000` by default. A health check is available at `GET /`.

---

## 🔑 Environment Variables

Create a `.env` file in the project root:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret

# Stripe
STRIPE_SECRET_KEY=your_stripe_secret_key
STRIPE_WEBHOOK_SECRET=your_stripe_webhook_signing_secret
CLIENT_URL=http://localhost:3000

# Email (Nodemailer / Gmail)
EMAIL=your_email_address
EMAIL_PASS=your_email_app_password
```

> ⚠️ Never commit your `.env` file. Keep it in `.gitignore`.

---

## 📡 API Endpoints

Protected routes need the header `Authorization: Bearer <token>`.

### Auth

| Method | Endpoint | Access | Description |
|---|---|---|---|
| POST | `/api/auth/register-super-admin` | Public | Create the super admin (only one allowed) |
| POST | `/api/auth/login` | Public | Log in and receive a JWT |

### Plans

| Method | Endpoint | Access | Description |
|---|---|---|---|
| POST | `/api/plans` | Super Admin | Create a plan |
| GET | `/api/plans` | Super Admin | List plans |
| PUT | `/api/plans/:id` | Super Admin | Update a plan |
| DELETE | `/api/plans/:id` | Super Admin | Delete a plan |

### Companies

| Method | Endpoint | Access | Description |
|---|---|---|---|
| POST | `/api/companies` | Super Admin | Create a company |
| GET | `/api/companies` | Super Admin | List companies |
| PUT | `/api/companies/:id` | Super Admin | Update a company |
| DELETE | `/api/companies/:id` | Super Admin | Delete a company |

### Users

| Method | Endpoint | Access | Description |
|---|---|---|---|
| POST | `/api/users` | Admin, Super Admin | Create a user (checks plan limit, sends welcome email) |
| GET | `/api/users` | Admin, Super Admin | List users with pagination |
| DELETE | `/api/users/:id` | Admin | Soft delete a user |

### Projects

| Method | Endpoint | Access | Description |
|---|---|---|---|
| POST | `/api/projects` | Admin | Create a project (checks plan limit and expiry) |
| GET | `/api/projects` | Admin | List projects with pagination |
| GET | `/api/projects/my-projects` | User | List projects assigned to the user |

### Tasks, Comments and Activity

| Method | Endpoint | Access | Description |
|---|---|---|---|
| POST | `/api/tasks` | Admin | Create a task with a generated task ID |
| POST | `/api/comments` | Authenticated | Add a comment to a task |
| GET | `/api/comments/:taskId` | Authenticated | List comments on a task |
| DELETE | `/api/comments/:id` | Author or Admin | Delete a comment |
| GET | `/api/activity/:taskId` | Authenticated | View status-change history for a task |

### Payments

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/payments/create-checkout` | Create a Stripe Checkout session for a company and plan |
| POST | `/api/webhooks/stripe` | Receive Stripe events (signature verified) |

### Task Statuses

`To-Do` · `In-Progress` · `Done` · `Testing` · `QA-Verified` · `Re-Open` · `Deployment`

---

## 💳 How Subscriptions Work

1. The super admin creates a **plan** (name, price, user limit, project limit).
2. A **company** is created in a `pending` state.
3. A checkout session is created for the company and plan through Stripe.
4. After the customer pays, Stripe sends a `checkout.session.completed` event to the webhook.
5. The webhook **verifies the signature**, marks the company `active` and `paid`, attaches the plan, and sets the plan expiry date.
6. From then on, the auth middleware **blocks access** once the plan expires, and the user and project services **enforce the plan limits**.

---

## 🔮 Future Improvements

- Expose the remaining task routes (list, update, delete) and align the task schema with the service layer
- Protect the payment checkout route with authentication
- Replace the plaintext password in onboarding emails with a secure set-password link
- Recurring subscription billing through Stripe Subscriptions
- Swagger / OpenAPI documentation
- Rate limiting and request logging
- Automated tests (Jest and Supertest)
- Docker support and cloud deployment

---

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

## 👨‍💻 Author

**Jainish Devpura**

- GitHub: [Jainishd24](https://github.com/Jainishd24)
- LinkedIn: [jainish-devpura](https://www.linkedin.com/in/jainish-devpura/)
- Email: jainishdevpura24@gmail.com

---

⭐ If you found this project useful, consider giving it a star on GitHub!

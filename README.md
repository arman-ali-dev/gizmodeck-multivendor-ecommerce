# GizmoDeck.Co MultiVendor E-Commerce Platform

**A full-stack multivendor e-commerce platform where admins manage the ecosystem, sellers run their stores, and customers shop seamlessly.**

<br/>

> A powerful multivendor e-commerce system built with **React + Spring Boot + MySQL** — featuring role-based access for **Admins, Sellers & Customers**, Stripe payment integration, OTP email verification, and separate dashboards for every role.

<br/>

<div align="center">

[Features](#features) • [Roles](#role-permissions) • [Tech Stack](#tech-stack) • [Screenshots](#screenshots) • [Installation](#installation)

</div>

---

## Features

### Authentication

- **Register & Login** for Customers and Sellers
- **OTP Email Verification** for account security
- **JWT-based** session management
- Role-based access control: **Admin / Seller / Customer**

---

### Admin Dashboard

- **Manage Sellers** — approve or reject seller registration requests
- **Manage Users** — view and control all registered customers
- **Manage Categories** — create, update, and delete product categories
- **Manage Coupon Codes** — create discounts, set expiry, and control usage limits

---

### Seller Dashboard

- **Add, Edit & Delete** products with images, price, stock, and category
- **Manage Orders** — view and update order statuses for their store
- **Earnings & Revenue Stats** — visual analytics of sales performance
- Full control over their own product catalog

---

### Customer Experience

- Browse products from **multiple sellers** on one platform
- **Cart & Wishlist** — save and manage items before buying
- **Place Orders** securely via **Stripe Payment Gateway**
- **Track Orders** — real-time order status updates
- **Reviews & Ratings** — rate purchased products
- **Coupon & Discount System** — apply promo codes at checkout

---

### Product Discovery

- **Search & Filter** products by category, price, and rating
- **Sort** by newest, price, or popularity

---

### Payment

- Secure checkout powered by **Stripe**
- Support for card payments
- Payment confirmation and order generation on success

---

## Tech Stack

| Layer        | Technology                   |
| ------------ | ---------------------------- |
| **Frontend** | React.js, Material UI (MUI)  |
| **Backend**  | Spring Boot, Spring Security |
| **Database** | MySQL                        |

---

## Screenshots

### Login Page

![Login](screenshots/login.png)

### Register Page

![Register](screenshots/register.png)

### Home Page

![Home](screenshots/home.png)

### Product Listing

![Products](screenshots/product-listing.png)

### Product Detail

![Product Detail](screenshots/product-detail.png)

### Cart

![Cart](screenshots/cart.png)

### Wishlist

![Wishlist](screenshots/wishlist.png)

### Checkout & Stripe Payment

![Checkout](screenshots/checkout.png)
![Checkout](screenshots/stripe-payment.png)

### 📬 Order Tracking

![Orders](screenshots/order-tracking.png)

### Seller Dashboard

![Seller Dashboard](screenshots/seller-dashboard.png)

### Admin Dashboard

![Admin Dashboard](screenshots/admin-dashboard.png)

---

## Installation

### Prerequisites

Make sure the following are installed:

- [Node.js](https://nodejs.org/) (v16+)
- [Java JDK](https://www.oracle.com/java/technologies/downloads/) (v17+)
- [Maven](https://maven.apache.org/)
- [MySQL](https://www.mysql.com/) (v8+)
- [Stripe Account](https://dashboard.stripe.com/register) _(for payment keys)_

---

### Frontend Setup

```bash
# Navigate to frontend directory
cd frontend

# Install dependencies
npm install

# Start development server
npm start
```

> Runs on: `http://localhost:5173`

---

### Backend Setup

```bash
# Navigate to backend directory
cd backend

# Run the Spring Boot application
mvn spring-boot:run
```

> Runs on: `http://localhost:8081`

---

## Author

<div align="center">

**Arman Ali**
[LinkedIn](https://www.linkedin.com/in/armaan-ali-dev/)

</div>

---

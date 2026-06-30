# 🍽️ Food Delivery Web Application

## Overview

Food Delivery Web Application is a full-stack MERN application that enables users to browse food items, place orders, and make secure online payments. The application also includes an admin dashboard for managing food items and customer orders.

## Tech Stack

- React.js
- Node.js
- Express.js
- MongoDB
- JWT Authentication
- Stripe Payment Gateway

## Features

### Customer
- User registration and login
- Browse food items by category
- Add and remove items from the cart
- Place food orders
- Secure online payment using Stripe
- View order history and order status

### Admin
- Add, update, and delete food items
- Manage customer orders
- Update order status

## Application Flow

1. Users register or log in to the application.
2. The home page displays available food items categorized for easy browsing.
3. Users add desired items to their shopping cart.
4. The cart calculates the total amount and proceeds to checkout.
5. Orders are placed after successful payment through Stripe.
6. Order details are stored in MongoDB and displayed in the user's order history.
7. Administrators manage food items and update customer order statuses through the admin dashboard.

## Project Structure

```
Food Delivery App
├── frontend    # Customer application
├── backend     # Express server and REST APIs
├── admin       # Admin dashboard
└── database    # MongoDB
```

## Working

The frontend communicates with the backend through REST APIs. The backend handles authentication, food management, cart operations, payment processing, and order management. MongoDB stores user, food, cart, and order data, while JWT secures authenticated routes. Stripe is integrated to process online payments securely.

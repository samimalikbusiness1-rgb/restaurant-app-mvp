# 📱 Mobile App Development — Semester Project & All Assignments

# Assignment 1&2
## 🍽️ Bite Club — Restaurant App
Bite Club is a restaurant application developed using React Native (Expo), Node.js, Express.js, and MongoDB. The application allows customers to explore food items, manage their cart, place orders, and make table reservations. It also includes a manager role for managing menu items and orders.

## 🚀 Tech Stack

| Layer             | Technology                      |
| ----------------- | ------------------------------- |
| Mobile App        | React Native, Expo              |
| Backend           | Node.js, Express.js             |
| Database          | MongoDB Atlas / MongoDB Compass |
| Authentication    | JWT (JSON Web Token)            |
| Password Security | bcrypt                          |
| API Testing       | Thunder Client                  |
| Development Tools | Visual Studio Code, PowerShell  |

## ✨ Features

### 👤 Customer Features

- Customer registration and login
- JWT-based authentication
- Browse available food items
- Add and remove items from the cart
- Update item quantities
- View subtotal, delivery charges, and total amount
- Place food orders
- Select payment methods: Cash on Delivery, Card, Easypaisa, and JazzCash
- View personal order history
- Cancel pending orders
- Check table availability
- Make and cancel table reservations
- View and update profile information

### 👨‍💼 Manager Features

- Manager login with role-based access
- Add new food items
- Update existing menu items
- Delete menu items
- View all customer orders
- Update order status
- Manage restaurant orders through the manager dashboard


## 🗂️ Project Structure

```text
bite-club/
│
├── src/
│   └── app/
│       └── index.tsx
│
├── server/
│   ├── config/
│   │   └── db.js
│   │
│   ├── middleware/
│   │   └── authMiddleware.js
│   │
│   ├── models/
│   │   ├── Menu.js
│   │   ├── Order.js
│   │   ├── Reservation.js
│   │   ├── Table.js
│   │   ├── TableStatus.js
│   │   └── User.js
│   │
│   ├── routes/
│   │   ├── auth.js
│   │   ├── menu.js
│   │   ├── orders.js
│   │   └── reservation.js
│   │
│   ├── .env
│   ├── package.json
│   ├── server.js
│   └── seed.js
│
└── README.md
```


## ⚙️ Installation & Setup

### 1. Install Frontend Dependencies

npm install

### 2. Install Backend Dependencies

cd server
npm install

### 3. Configure Environment Variables

PORT=5000
MONGODB_URI=mongodb connection string
ADMIN_NAME=Restaurant Manager
ADMIN_EMAIL=manager email
ADMIN_PASSWORD=manager password

### 4. Start the Backend Server

npm run dev

The backend runs at:

http://localhost:5000

Health check endpoint:

http://localhost:5000/api/health

### 5. Start the Expo App

Open second terminal:
npx expo start

Scan the QR code using Expo Go to run the application on your phone.

## 🗄️ Database

The database supports:

- User accounts and authentication
- Food menu items
- Customer orders
- Table reservations
- Restaurant table availability

## 🚪 Login Credentials

| **Role** | **Email**             | **Password** |
| -------- | --------------------- | ------------ |
| Customer | customer@biteclub.com | Password123  |
| Manager  | manager@gmail.com     | Password123  |

## 📡 API Endpoints

Base URL:
http://localhost:5000

### 🔑 Authentication —

| Method | Endpoint           | Description         |
| ------ | ------------------ | ------------------- |
| POST   | `/api/auth/signup` | Register a customer |
| POST   | `/api/auth/login`  | Log in a user       |

### 🍔 Menu —

| Method | Endpoint        | Access  | Description              |
| ------ | --------------- | ------- | ------------------------ |
| GET    | `/api/menu`     | Public  | Get available menu items |
| POST   | `/api/menu`     | Manager | Add a food item          |
| PATCH  | `/api/menu/:id` | Manager | Update a food item       |
| DELETE | `/api/menu/:id` | Manager | Delete a food item       |

### 🛒 Orders —

| Method | Endpoint                 | Access        | Description                      |
| ------ | ------------------------ | ------------- | -------------------------------- |
| POST   | `/api/orders`            | Authenticated | Place a new order                |
| GET    | `/api/orders/my`         | Authenticated | Get the logged-in user's orders  |
| GET    | `/api/orders`            | Manager       | Get all customer orders          |
| PATCH  | `/api/orders/:id/cancel` | Authenticated | Cancel an eligible pending order |
| PATCH  | `/api/orders/:id/status` | Manager       | Update an order's status         |

Available order statuses include `Pending`, `Preparing`, `Ready`, `Served`, and `Cancelled`.

### 📅 Reservations

| Method | Endpoint                                       | Access | Description                                              |
| ------ | ---------------------------------------------- | ------ | -------------------------------------------------------- |
| GET    | `/api/reservations/availability`               | Public | Check available tables for a date, time, and guest count |
| POST   | `/api/reservations`                            | Public | Create a table reservation                               |
| GET    | `/api/reservations/tables/status`              | Public | Get the status of restaurant tables                      |
| PATCH  | `/api/reservations/tables/:tableNumber/status` | Public | Update a table's status                                  |
| POST   | `/api/reservations/cancel`                     | Public | Cancel a reservation                                     |
| GET    | `/api/reservations`                            | Public | Get all reservations                                     |

## 🧪 API Testing

The backend APIs can be tested using Postman or Thunder Client.

1. Start the backend server.
2. Test `GET /api/health`.
3. Register a customer using `POST /api/auth/signup`.
4. Log in using `POST /api/auth/login`.
5. Use the returned JWT token for protected endpoints.
6. Retrieve menu items using `GET /api/menu`.
7. Test order creation and order history.
8. Test reservation availability and table booking.
9. Log in as a manager to test menu management and order status updates.

## 💳 Payment Information

The application provides payment-method selection for Cash on Delivery, Card, Easypaisa, and JazzCash. Selecting a payment method does not itself process an online payment; a payment gateway integration would be required for real transactions.




# Assignment 3 – Pandora Portal

The third assignment focused on identifying a real business problem, proposing a digital solution, and developing a mobile application.

**Pandora Portal** is a mobile application developed specifically for the shops operating under Pandora. It provides a centralized platform to manage shop registrations, shop information, membership applications, and important updates.

## Project Overview

Pandora Portal helps manage the shops associated with Pandora through a digital platform. It allows administrators to register shops, manage their details, review membership applications, and maintain organization records.

## Main Features

- **Home Dashboard:** Provides access to available services and important information.
- **Shop Management:** Allows administrators to manage Pandora's registered shops.
- **Shop Registration:** Provides a form to register shops.
- **Membership Applications:** Allows administrators to approve or reject membership requests.
- **Shop Information:** Displays shop names, addresses, and details.
- **Shop Status:** Supports active, suspended, and inactive statuses.
- **Announcements:** Displays important updates and notifications.
- **Important Contacts:** Provides relevant contact information.
- **Emergency Information:** Provides emergency-related information.
- **Admin Panel:** Allows the super admin to manage shop records and registrations.

## Technologies Used

- React Native
- Expo
- JavaScript
- Node.js
- MongoDB

## Screenshots

Screenshots of Pandora Portal are included to demonstrate its home dashboard, shop management, registration forms, and admin features.

## Conclusion

Pandora Portal provides a centralized digital management system for Pandora's shops, making shop registration, information management, and administrative tasks easier and more organized.



# Assignment 4 – Freelancing Platforms

The fourth assignment focused on exploring international freelancing platforms and creating professional freelancing profiles.

We were required to register on different freelancing websites, create accounts, and set up professional profiles to understand how freelancing platforms work.

## Freelancing Platforms

The following four platforms were selected for this assignment:

1. **Upwork** – [https://www.upwork.com/](https://www.upwork.com/)
2. **Truelancer** – [https://www.truelancer.com/](https://www.truelancer.com/)
3. **Freelancer.com** – [https://www.freelancer.com/](https://www.freelancer.com/)
4. **PeoplePerHour** – [https://www.peopleperhour.com/](https://www.peopleperhour.com/)

## Activities Performed

- Registered accounts on all four freelancing platforms.
- Logged into each platform.
- Created professional freelancing profiles.
- Added profile information and professional details.
- Added relevant skills and development expertise.
- Explored platform interfaces and features.
- Understood how freelancers present their skills and services.
- Explored client projects and freelancing opportunities.
- Learned about bidding systems and free proposal options.

## Screenshots

Screenshots of all four completed freelancing profiles are included in A4 folder as proof of account creation and profile setup.

## Conclusion

This assignment helped us understand international freelancing platforms, professional profile creation, and how to explore freelancing opportunities in the mobile application development field.

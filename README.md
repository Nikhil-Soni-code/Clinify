# Clinify – Doctor Appointment Booking Platform

**Clinify** is a full-stack healthcare web application that simplifies doctor appointment booking and management. It provides role-based access for **Patients**, **Doctors**, and **Administrators**, each with dedicated dashboards and workflows. The platform supports **secure online payments** and delivers a scalable, user-friendly experience built on the **MERN stack**.

---

## 🛠 Tech Stack

* **Frontend:** React.js, Tailwind CSS
* **Backend:** Node.js, Express.js
* **Database:** MongoDB
* **Authentication & Authorization:** JWT (Role-based access)
* **Payments:** Stripe, Razorpay
* **APIs:** RESTful APIs

---

## 🔑 Core Features

### Role-Based Authentication

**Patient**

* Register and log in securely
* Book, reschedule, or cancel doctor appointments
* Multiple payment options (Cash, Stripe, Razorpay)
* Manage personal profile and appointment history

**Doctor**

* Dedicated dashboard with earnings and appointment insights
* View and manage patient appointments
* Update availability, consultation fees, and profile details

**Admin**

* Centralized dashboard with platform analytics
* Create, update, and manage doctor profiles
* Monitor and control all appointments

---

## 🏠 User Interface Overview

* **Home:** Doctor search by specialty, featured doctors, and quick navigation
* **Doctors Listing:** Filter doctors by specialization and availability
* **Doctor Profile:** View qualifications, experience, and book appointments
* **User Profile:** Edit personal details and track appointments
* **Admin Panel:** Platform-wide control and analytics

---

## 💳 Payment System

Clinify integrates secure and reliable payment gateways:

* **Cash on Appointment**
* **Stripe** for card-based payments
* **Razorpay** for UPI and regional payment support

All transactions are handled securely and mapped to appointment records.

---

## 📂 Project Structure

```plaintext
Clinify/
├── frontend/        # React.js frontend
├── backend/         # Node.js & Express backend
├── models/          # MongoDB schemas
├── controllers/     # Business logic
├── routes/          # API routes
├── middleware/      # Auth & error handling
├── config/          # Configuration files
├── utils/           # Utility helpers
└── .env.example     # Environment variable template
```

---

## ⚙️ Local Setup

1. **Clone the repository**

```bash
git clone https://github.com/Nikhil-Soni-code/Clinify.git
cd Clinify
```

2. **Install dependencies**

```bash
cd backend
npm install
cd ../frontend
npm install
```

3. **Environment Variables**
   Create a `.env` file in the backend directory:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
STRIPE_SECRET_KEY=your_stripe_key
RAZORPAY_KEY_ID=your_razorpay_key
RAZORPAY_KEY_SECRET=your_razorpay_secret
```

4. **Run the application**

```bash
# Backend
npm run dev

# Frontend (in another terminal)
npm run dev
```

---

## 🚀 Highlights

* Secure JWT-based authentication with role separation
* End-to-end appointment lifecycle management
* Optimized REST APIs and MongoDB queries
* Responsive and accessible UI with Tailwind CSS
* Scalable architecture suitable for real-world healthcare systems

---

## 🤝 Contributing

Contributions are welcome. Fork the repository, create a feature branch, and submit a pull request.

---

## 📜 License

This project is for educational and portfolio purposes.

---

## 🌟 Acknowledgements

Built using open-source technologies including MongoDB, Express.js, React.js, Node.js, Stripe, and Razorpay.

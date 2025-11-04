# 🏠 HomelyHub

**HomelyHub** is a full-stack web application built using the **MERN Stack (MongoDB, Express.js, React.js, Node.js)**.
It allows users to find, list, and book accommodations such as homes, villas, and rooms, with features like authentication, property filters, and secure booking.

---

## 🚀 Overview

HomelyHub was developed during my one-month online internship at **Webstack Academy**.
It provides a complete end-to-end experience for users — from property search and filtering to booking and payment.
The project gave me hands-on experience in full-stack development using the MERN stack.

---

## 🧩 Tech Stack

* **Frontend:** React.js, HTML, CSS, JavaScript, Bootstrap
* **Backend:** Node.js, Express.js
* **Database:** MongoDB (Mongoose ODM)
* **Authentication:** JWT (JSON Web Token)
* **Email Service:** Mailtrap
* **Image Management:** ImageKit
* **Package Manager:** npm

---

## ⚙️ Installation & Setup

1. **Clone the repository**

   ```bash
   git clone https://github.com/<your-username>/HomelyHub.git
   cd HomelyHub
   ```

2. **Install dependencies**

   ```bash
   cd backend
   npm install
   cd ../frontend
   npm install
   ```

3. **Configure environment variables**
   Create a `.env` file in the `backend` folder and add:

   ```env
   PORT=8080
   MONGO_URI=mongodb://localhost:27017/homelyhub
   JWT_SECRET=<your_jwt_secret>
   JWT_COOKIE_EXPIRES_IN=90
   MAILTRAP_SMTP_HOST=sandbox.smtp.mailtrap.io
   MAILTRAP_SMTP_PORT=2525
   MAILTRAP_SMTP_USER=<your_mailtrap_user>
   MAILTRAP_SMTP_PASS=<your_mailtrap_pass>
   ```

4. **Start the servers**

   ```bash
   # Backend
   cd backend
   npm run dev

   # Frontend
   cd ../frontend
   npm run dev
   ```

   * Frontend runs on: `http://localhost:5173`
   * Backend runs on: `http://localhost:8080`

---

## 🗃️ Database Collections

* **users** → stores user details and profile data
* **properties** → stores property details, amenities, and pricing
* **bookings** → stores booking info including user, property, and payment details

---

## 🌟 Key Features

* User signup, login, and JWT-based authentication
* Profile management (edit profile, update password, upload avatar)
* Search, filter, and view properties
* Add new property listings
* Booking and payment workflow
* Fully responsive UI

---

## 🙌 Acknowledgement

Developed by **Harshitha S**
Final Year M.Tech Student, *Vellore Institute of Technology*
Guided by **Webstack Academy** during MERN Stack Internship (Sept–Oct 2024)

---

Would you like me to make this version slightly more **visually appealing** with badges (like “Made with ❤️ in MERN” and tech icons)? It’ll still fit on one page.

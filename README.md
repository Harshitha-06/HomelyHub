# 🏡 HomelyHub

HomelyHub is a **MERN Stack web application** designed to help users **find, book, and manage accommodations** such as houses, villas, and rooms.  
It provides a seamless platform for users to browse, filter, and book stays with secure authentication and responsive design.

---

## 👩‍💻 Developed By
**Harshitha S**  
Final Year M.Tech Student, Vellore Institute of Technology  
Completed as part of the **MERN Stack Internship Project** at **Webstack Academy (September – October)**

---

## 💻 Tech Stack Used

**Frontend:** React.js, HTML, CSS, JavaScript  
**Backend:** Node.js, Express.js  
**Database:** MongoDB  
**Authentication:** JWT (JSON Web Token)  
**Image Handling:** ImageKit  
**Email Services:** Mailtrap  

---

## 🚀 Project Overview

HomelyHub allows users to:
- Search for properties by **location, dates, and number of guests**
- Filter results by **price, property type, and amenities**
- View **detailed property pages** with images, maps, and descriptions
- Create an account, log in, and manage **profile details**
- Add, edit, and view **own accommodations**
- Book stays and **simulate payments**
- View all confirmed bookings under **My Bookings**

---

## 🧩 Project Architecture

The project follows the **MERN Stack architecture**:
- **React.js** handles the frontend UI and dynamic components.
- **Express.js + Node.js** serve as the backend for API handling and authentication.
- **MongoDB** stores user, property, and booking data.
- **Mongoose** is used for schema design and database connection.
- **JWT** secures user authentication.
- **ImageKit** handles property image uploads.
- **Mailtrap** manages email communication during development.

---

## ⚙️ Installation and Setup

Follow these steps to run the project locally 👇  

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/Harshitha-06/HomelyHub.git

Got it 👍 — here’s only the clean **copy-paste section** (no extras):

````markdown
**## 2️⃣ Navigate to the Project Directory**
```bash
cd HomelyHub
````

## 3️⃣ Install Dependencies

**For backend:**

```bash
cd backend
npm install
```

**For frontend:**

```bash
cd ../frontend
npm install
```

## 🧠 Environment Variables

Create a `.env` file inside the **backend** folder and add the following:

```
PORT=8080
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
JWT_EXPIRES_IN=7d
MAILTRAP_USER=your_mailtrap_username
MAILTRAP_PASS=your_mailtrap_password
IMAGEKIT_PUBLIC_KEY=your_imagekit_public_key
IMAGEKIT_PRIVATE_KEY=your_imagekit_private_key
IMAGEKIT_URL_ENDPOINT=your_imagekit_url_endpoint
```

## ▶️ Run the Project

**Start the backend server:**

```bash
cd backend
npm run dev
```

**Start the frontend development server:**

```bash
cd ../frontend
npm run dev
```

Frontend runs on: [http://localhost:5173](http://localhost:5173)
Backend runs on: [http://localhost:8080](http://localhost:8080)

## 🌍 Deployment

You can deploy the project using:

* **Frontend:** Vercel or Netlify
* **Backend:** Render or Railway
* **Database:** MongoDB Atlas

## 📸 Screenshots (Optional)

Add screenshots after deployment:

* Home Page
* Property Details Page
* Add Property Form
* My Bookings Page

## 🏁 Conclusion

HomelyHub demonstrates a complete MERN Stack web application with secure authentication, property management, and real-time image handling.
It provides a strong foundation for building scalable and interactive full-stack projects.

```



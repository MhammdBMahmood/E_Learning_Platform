# E-Learning Platform API

A RESTful API for an E-Learning Platform backend built with **Node.js**, **Express**, and **MongoDB (Mongoose)**. It follows a clean MVC-style architecture featuring JWT authentication, user & course management, lessons, enrollments, async error handling, and centralized error responses.

## ✨ Features

* **Authentication & Authorization:** Secure user registration/login with JWT token generation (`utils/generateToken.js`) and route protection middleware (`middleware/authMiddleware.js`).
* **User Management:** Manage user profiles and roles via `userController.js` and `userRoutes.js`.
* **Courses & Lessons:** Create and manage courses (`course.js`, `courseController.js`) along with associated lessons (`lesson.js`, `lessonController.js`).
* **Enrollments:** Handle student enrollments in courses through `enrollment.js`, `enrollmentController.js`, and `enrollmentRoute.js`.
* **Async & Centralized Error Handling:** Dedicated `asynchandler.js` wrapper, custom `errorResponse.js` utility, and global `errorHandler.js` middleware.
* **Modular Architecture:** Clear separation of concerns across `config/`, `models/`, `controllers/`, `routes/`, `middleware/`, and `utils/`.

## 📁 Project Structure

```text
E_Learning_Platform-main/
├── config/
│   └── db.js                      # Database connection setup
├── controllers/
│   ├── authController.js          # Authentication logic
│   ├── courseController.js        # Course management logic
│   ├── enrollmentController.js    # Enrollment management logic
│   ├── lessonController.js        # Lesson management logic
│   └── userController.js          # User management logic
├── middleware/
│   ├── asynchandler.js            # Async error wrapper middleware
│   ├── authMiddleware.js          # Authentication & route protection
│   └── errorHandler.js            # Global error handling middleware
├── models/
│   ├── course.js                  # Course Mongoose schema
│   ├── enrollment.js              # Enrollment Mongoose schema
│   ├── lesson.js                  # Lesson Mongoose schema
│   └── user.js                    # User Mongoose schema
├── routes/
│   ├── authRoutes.js              # Authentication endpoints
│   ├── courseRouter.js            # Course endpoints
│   ├── enrollmentRoute.js         # Enrollment endpoints
│   └── userRoutes.js              # User endpoints
├── utils/
│   ├── errorResponse.js           # Custom error response class
│   └── generateToken.js           # JWT token generation helper
├── .gitignore
├── package.json
├── package-lock.json
└── server.js                      # Application entry point
```

## 🛠️ Tech Stack

* **Runtime:** Node.js
* **Framework:** Express.js
* **Database:** MongoDB with Mongoose ODM
* **Authentication:** JSON Web Tokens (JWT)

## 📌 API Modules

> Note: Check `server.js` for the exact base prefix (e.g., `/api` or `/api/v1`) and individual route files for supported HTTP methods.

| Module | Route File | Description |
| :--- | :--- | :--- |
| **Auth** | `authRoutes.js` | User registration, login, and authentication |
| **Users** | `userRoutes.js` | Manage user accounts and profiles |
| **Courses** | `courseRouter.js` | Create, read, update, and delete courses |
| **Enrollments** | `enrollmentRoute.js` | Manage student course enrollments |


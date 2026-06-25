# 🔐 User Authentication & Admin Dashboard

A modern **User Authentication System** built with **HTML, CSS, and JavaScript**. The project includes **Registration**, **Login Authentication**, and a **Responsive Admin Dashboard**. User credentials are validated using **Regular Expressions (Regex)** and stored in the browser's **Local Storage**. After successful login, users are redirected to a modern dashboard interface.

---

# 🚀 Features

### 👤 User Registration

* Register a new account
* Client-side form validation
* Regex-based input validation
* Dynamic error messages
* Store user credentials using Local Storage

### 🔑 User Login

* Email and password authentication
* Compare entered credentials with Local Storage
* Redirect to dashboard after successful login
* Display error message for invalid credentials

### 📊 Admin Dashboard

* Responsive sidebar navigation
* Welcome header
* User profile section
* Statistics cards
* Recent activity panel
* Logout button

### 🎨 UI Features

* Dark Theme Design
* Responsive Layout
* Modern Card Components
* Smooth Hover Effects
* Font Awesome Icons
* Mobile-Friendly Design

---

# 🛠️ Technologies Used

* HTML5
* CSS3
* JavaScript (ES6)
* Local Storage API
* Regular Expressions (Regex)
* Font Awesome

---

# 📂 Project Structure

```text
Authentication-Dashboard/
│
├── index.html          # Registration Page
├── login.html          # Login Page
├── home.html           # Dashboard Page
├── style.css           # Stylesheet
├── app.js              # Registration Logic
├── login.js            # Login Authentication
├── dashboard.js        # Dashboard Functionality
└── README.md
```

---

# ✨ Application Workflow

```text
User Opens Website
        │
        ▼
 Registration Page
        │
        ▼
Fill Registration Form
        │
        ▼
Regex Validation
        │
   ┌────┴────┐
   │         │
 Invalid   Valid
   │         │
Show Error  Store Data
             │
             ▼
        Local Storage
             │
             ▼
        Redirect to Login
             │
             ▼
 Enter Email & Password
             │
             ▼
 Compare with Stored Data
             │
      ┌──────┴──────┐
      │             │
   Incorrect     Correct
      │             │
 Error Message   Dashboard
```

---

# 📋 Registration Validation Rules

### First Name

* Required
* 3–15 alphabetic characters only

### Last Name

* Required
* 3–15 alphabetic characters only

### Email

* Must follow a valid email format

Example:

```text
user@gmail.com ✅
usergmail.com ❌
```

### Mobile Number

* Exactly 10 digits
* Must start with 6, 7, 8, or 9

### Password

* 8–15 characters
* At least one uppercase letter
* At least one lowercase letter
* At least one number
* Supports special characters

Example:

```text
Password1 ✅
password ❌
PASSWORD ❌
Pass123 ❌
```

---

# 💾 Local Storage

The application stores:

```text
email
password
```

These credentials are retrieved during login to authenticate the user.

---

# 📊 Dashboard Features

### Sidebar

* Home
* Profile
* Analytics
* Settings
* Messages
* Logout

### Header

* Welcome Message
* User Profile

### Statistics Cards

* 👥 Total Users
* 💰 Revenue
* 🛒 Orders
* ✉️ Messages

### Recent Activity

* New User Registration
* Order Updates
* Payment Status
* Password Changes

---

# 📱 Responsive Design

The application is fully responsive and optimized for:

* 💻 Desktop
* 💼 Laptop
* 📱 Tablet
* 📲 Mobile Devices

---

# 📖 JavaScript Concepts Used

* DOM Manipulation
* Event Listeners
* Form Validation
* Regular Expressions (Regex)
* Arrays
* Objects
* Arrow Functions
* Local Storage API
* Conditional Statements
* preventDefault()
* Window Location Redirect

---

# 🎯 Learning Outcomes

This project demonstrates:

* Building responsive web forms
* Client-side validation using Regex
* Browser Local Storage
* Login authentication workflow
* Responsive dashboard design
* CSS Flexbox & Grid
* Modern UI development
* JavaScript DOM manipulation

---

# 🔮 Future Enhancements

* 🔐 Secure Password Hashing
* ☁️ Backend Integration (Node.js/Express)
* 🗄️ Database Support (MongoDB/MySQL)
* 👥 Multiple User Accounts
* 🔑 JWT Authentication
* 📧 Email Verification
* 👁️ Show/Hide Password
* 🌙 Dark/Light Theme Toggle
* 📊 Interactive Charts
* 🔔 Notifications
* 👤 User Profile Management

---

# 👨‍💻 Author

**Sandeep Banvari**

* GitHub: https://github.com/sandeepbanvari
* LinkedIn: https://www.linkedin.com/in/sandeep-banvari/

---

# ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub. Your support motivates future improvements and helps others discover the project.

---

# 📄 License

This project is licensed under the **MIT License**. You are free to use, modify, and distribute it for learning, educational, and personal projects.

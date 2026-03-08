# 📚 Library Management System (Frontend Prototype)

A simple **Library Management System simulation** built using **HTML and CSS**.

This project demonstrates how a library workflow could function with **three user roles: Admin, Librarian, and Student**. It allows managing students, adding books, issuing books, returning books, and searching records.

⚠️ This project is a **frontend-only prototype** built for learning purposes and does not include a backend or database.

---

# 🧠 Project Goal

The goal of this project was to understand:

- Role based systems
- Frontend application structure
- Handling data using JavaScript objects
- Browser storage using `localStorage`
- Designing interactive UI using HTML and CSS

---

# ⚙️ Technologies Used

- HTML5
- CSS3
- Browser LocalStorage

---

# 👥 User Roles

## 🔐 Admin
Admin manages student records.

Features:
- Add student details
- View student list
- Delete student records

---

## 📖 Librarian
The librarian manages books and circulation.

Features:
- Add books
- View book inventory
- Issue books to students
- Return issued books

---

## 🎓 Student
Students can view their profile and search books.

Features:
- Login using student ID
- View personal information
- Search books
- View issued books

---

# 💾 Data Storage

All data such as:

- books
- students
- issued records

are stored in the browser using **localStorage**.

This means:

- Data will reset if browser storage is cleared
- The system is not persistent across devices

---

# 🔑 Demo Login Credentials

For demonstration purposes the system uses hardcoded credentials.

| Role | Password |
|-----|------|
Admin | `au@cvsr%`
Librarian | `au@cvsr#`
Student | `au@123456`

Students must also enter their **Student ID**.

---

# 📸 Application Screenshots

## Login Page

![Login Page](assets/login.png)

---

## Admin Dashboard

![Admin Dashboard](assets/admin_dashboard.png)

---

## Admin Student Records

![Admin Dashboard](assets/admin_records.png)

---

## Librarian Dashboard

![Librarian Dashboard](assets/librarian_dashboard.png)

---

## Student Dashboard

![Student Dashboard](assets/student_dashboard.png)

---

## Book Records

![Add Book](assets/book.png)

---

## Issue Book

![Issue Book](assets/issue_book.png)

---

## View Books

![View Books](assets/view_books.png)

---

# ⚠️ Limitations

This project has several limitations:

- No backend server
- No real authentication system
- Data stored only in browser storage
- Passwords are hardcoded
- Not suitable for production use

---

# 🔮 Possible Improvements

Future improvements could include:

- Adding **Node.js + Express backend**
- Using **MongoDB or MySQL database**
- Implementing **secure authentication**
- Converting to **full stack application**
- Improving UI using **modern frameworks**

---

# 🚀 How to Run the Project

1. Download or clone the repository
2. Open the project folder
3. Run the application by opening: "authentication.html" in your browser.

---

# 📚 Learning Outcome

Through this project I learned:

- Structuring multi-page web applications
- Implementing role-based workflows
- Managing data using JavaScript
- Building interactive UI with HTML/CSS
- Using browser localStorage for persistence

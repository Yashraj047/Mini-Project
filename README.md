# 🚀 Mini Project - Social Posting Web App

Welcome to the **Mini Project**, a full-stack social posting web application built with Node.js, Express, MongoDB, and EJS. This project allows users to register, log in, create posts, like/unlike posts, and upload profile pictures. The application features secure authentication, file uploads, and a modern, responsive UI powered by Tailwind CSS.

---

## ✨ Features

- **User Registration & Login**  
  Secure sign-up and login with hashed passwords using bcrypt and JWT-based authentication.
- **Profile Management**  
  Users can upload and update their profile pictures.
- **Create, Edit & Like Posts**  
  Users can create new posts, edit their existing posts, and like/unlike posts.
- **Admin Post Deletion**  
  Only administrators can delete posts (feature ready for extension).
- **Responsive UI**  
  Clean and modern interface styled with Tailwind CSS.

---

## 🛠️ Tech Stack

- **Backend:** Node.js, Express.js  
- **Frontend:** EJS (Embedded JavaScript Templates), Tailwind CSS  
- **Database:** MongoDB (via Mongoose)  
- **Authentication:** JWT (JSON Web Tokens), bcrypt  
- **File Uploads:** Multer  

---

## 📂 Project Structure

```
Mini-Project-master/
│
├── app.js
├── package.json
├── README.md
├── config/
│   └── multerconfig.js
├── models/
│   ├── post.js
│   └── user.js
├── public/
│   └── images/
│       └── uploads/
├── views/
│   ├── edit.ejs
│   ├── index.ejs
│   ├── login.ejs
│   ├── profile.ejs
│   └── profileupload.ejs
└── info.txt
```

---

## 🚦 Getting Started

1. **Clone the repository**
   ```sh
   git clone <repository-url>
   cd Mini-Project-master
   ```

2. **Install dependencies**
   ```sh
   npm install
   ```

3. **Start MongoDB**  
   Ensure MongoDB is running locally on `mongodb://localhost:27017/miniproject`.

4. **Run the app**
   ```sh
   node app.js
   ```
   The server will start on [http://localhost:2000](http://localhost:2000).

---

## 📝 Usage

- **Register:** Create a new account on the home page.
- **Login:** Access your account and manage your profile.
- **Profile:** Upload a profile picture, create posts, like/unlike posts, and edit your posts.
- **Logout:** Securely log out from your account.

---

## 🤝 Contributing

Pull requests are welcome! For major changes, please open an issue first to discuss what you would like to change.

---

## 📄 License

This project is licensed under the ISC License.

---

## 💡 Notes

- Multer is used for handling file uploads (profile pictures).
- Passwords are securely hashed before storing in the database.
- JWT is used for session management and authentication.

---

## 🧑‍💻 Workspace Features

- Users can write posts ✍️  
- Login and register functionality 🔐  
- Logout functionality 🚪  
- Post creation 📝  
- Post like 👍  
- Post delete (only Administrator can delete) 🗑️  

---

Made with ❤️ by [Yashraj]


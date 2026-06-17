# 🗳️ Voting App (MERN Stack)

A full-stack **Voting Application** built using the MERN stack where users can vote securely and admins can manage candidates and results.

---

## 🚀 Features

* 🔐 User Authentication (Login / Register)
* 👤 Role-Based Access (Admin / User)
* 🗳️ Vote for candidates
* 📊 Real-time vote counting
* 🛠️ Admin dashboard to manage candidates
* ❌ Prevent multiple voting
* 🌐 RESTful APIs

---

## 🧑‍💻 Tech Stack

**Frontend:**

* React.js
* Axios
* CSS 

**Backend:**

* Node.js
* Express.js

**Database:**

* MongoDB

**Authentication:**

* JWT (JSON Web Tokens)

---

## 📂 Project Structure

```
Voting_App/
│
├── client/          # React Frontend
├── server/          # Node.js Backend
├── models/          # Database Models
├── routes/          # API Routes
├── controllers/     # Business Logic
└── config/          # DB & Environment Config
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the repository

```
git clone https://github.com/rahul6461/Voting_App.git
cd Voting_App
```

---

### 2️⃣ Install dependencies

#### Backend

```
cd server
npm install
```

#### Frontend

```
cd client
npm install
```

---

### 3️⃣ Setup Environment Variables

Create a `.env` file in the server folder:

```
PORT=5000
MONGO_URI=mongodb://localhost:27017/voting
JWT_SECRET=12345
```

---

### 4️⃣ Run the project

#### Start backend

```
cd server
npm start
```

#### Start frontend

```
cd client
npm start
```

---

## 🤝 Contributing

Pull requests are welcome. For major changes, please open an issue first.

---

## 📜 License

This project is open-source and available under the MIT License.

---

## 👨‍💻 Author

**Rahul Kushwah**

* GitHub: https://github.com/rahul6461

---

⭐ If you like this project, give it a star!

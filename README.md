

📝 To-Do List

![Node.js](https://img.shields.io/badge/Node.js-43853D?style=for-the-badge\&logo=node.js\&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=for-the-badge\&logo=express\&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge\&logo=mongodb\&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7E017?style=for-the-badge\&logo=javascript\&logoColor=black)

A simple and efficient **To-Do List Application** with a **Node.js + Express backend** and **MongoDB database**.
Easily **add, update, delete, and manage tasks** to stay productive! 

---
 Features

* ➕ Add new tasks
* ✅ Mark tasks as completed
* 📝 Edit existing tasks
* ❌ Delete tasks
* 📦 Persistent storage using MongoDB
* 🌐 RESTful API support

---

 Tech Stack

* **Backend:** Node.js, Express.js
* **Database:** MongoDB (Mongoose)
* **Frontend:** (Optional - plain HTML/React/Flutter can be connected)

---

 Project Structure

```
├── server.js          # Main entry point  
├── models/Task.js     # Mongoose schema  
├── routes/task.js     # API routes  
├── package.json       # Dependencies  
└── README.md          # Project info  
```

---

 API Endpoints

| Method | Endpoint     | Description     |
| ------ | ------------ | --------------- |
| GET    | `/tasks`     | Fetch all tasks |
| POST   | `/tasks`     | Add a new task  |
| PUT    | `/tasks/:id` | Update a task   |
| DELETE | `/tasks/:id` | Delete a task   |

---

Installation & Usage

1. **Clone the repository**

   ```bash
   git clone https://github.com/your-username/todo-list-backend.git
   cd todo-list-backend
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Setup environment variables**
   Create a `.env` file and add:

   ```
   MONGO_URI=your_mongodb_connection_string
   PORT=5000
   ```

4. **Run the server**

   ```bash
   npm start
   ```

5. Open **[http://localhost:5000](http://localhost:5000)** in your browser or use **Postman** to test APIs.

---

## 🚀 Future Enhancements

* 🔑 User authentication (Login/Signup)
* 🎨 Frontend UI (React / Flutter)
* ⏰ Deadlines & reminders
* 📂 Task categories & priorities

---

## 🤝 Contributing

Pull requests are welcome! If you’d like to suggest new features, open an issue first to discuss what you’d like to add.

---

## 🌟 Show your support

If you like this project, don’t forget to **⭐ the repo** to show your support!


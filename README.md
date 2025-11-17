# 📚 Books Manager — REST API + Responsive Frontend

A full-stack mini‑project built using **Node.js (Express)** for backend and a **modern responsive HTML/CSS/JS frontend**. This project allows you to **add, edit, delete, view, search, sort, and paginate books**.

---

## 🚀 Features

### ✅ Backend (Node.js + Express)

* RESTful API
* Endpoints for Create / Read / Update / Delete Books
* In‑memory storage (no database required)
* Supports JSON requests
* CORS-friendly
* .env support for PORT configuration
* Auto server restart with Nodemon

### 🎨 Frontend (HTML + CSS + Vanilla JS)

* Fully responsive modern UI
* Glassmorphism + gradient design
* Add Book form
* Edit Book panel
* Live search (title/author)
* Sorting (Newest, Oldest, A–Z, Z–A)
* Pagination (6 books per page)
* Raw JSON viewer (debug section)
* Smooth transitions + clean UX

---

## 📁 Project Structure

```
project-folder/
│── app.js                 # Node.js API server
│── package.json           # Dependencies & scripts
│── .env                   # Environment variables
│── public/
│     └── index.html       # UI frontend
└── node_modules/          # Installed packages
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone repository

```
git clone https://github.com/your-username/books-manager.git
cd books-manager
```

### 2️⃣ Install dependencies

```
npm install
```

### 3️⃣ Create `.env`

```
PORT=4000
```

### 4️⃣ Start development server

```
npm run dev
```

Server runs at:

```
http://localhost:4000/
```

If you open this URL, you'll see the **Books Manager Web UI**.

---

## 🧩 API Endpoints

### ➤ Get all books

```
GET /books
```

### ➤ Get single book

```
GET /books/:id
```

### ➤ Add new book

```
POST /books
Content-Type: application/json
{
  "title": "Book Title",
  "author": "Author Name",
  "year": 2024
}
```

### ➤ Update book

```
PUT /books/:id
Content-Type: application/json
{
  "title": "Updated Title",
  "author": "Updated Author",
  "year": 2023
}
```

### ➤ Delete book

```
DELETE /books/:id
```

---

## 🌐 Frontend

The frontend is located in:

```
public/index.html
```

It automatically connects to your API using:

```
API_BASE = location.origin
```

So no configuration required.

---

## 🛠 Technologies Used

* **Node.js**
* **Express.js**
* **HTML5**
* **CSS3** (glassmorphism + modern UI)
* **Vanilla JavaScript**
* **Nodemon** (optional dev tool)

---

## 🔥 Future Enhancements

* MongoDB database integration
* User authentication (JWT)
* Export/Import books as CSV
* Dark/Light mode toggle
* Deploy to Render / Vercel

---

## 🤝 Contributing

Pull requests are welcome! For major changes, please open an issue first to discuss what you’d like to add.

---

## 📜 License

This project is open‑source and available under the **MIT License**.

---

## ⭐ Show Support

If you like this project, please ⭐ star the repository!

Happy coding! 🚀

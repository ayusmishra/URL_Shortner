
# 🔗 URL Shortener Web App

A simple and efficient web application that converts long URLs into short, shareable links. Built with a modern tech stack, this app ensures fast redirection, easy link management, and a smooth user experience.

---

## 🚀 Features

* 🔗 **Shorten Long URLs** – Convert lengthy URLs into compact links
* ⚡ **Instant Redirection** – Fast and reliable link redirection
* 📋 **Copy to Clipboard** – One-click copy for shortened URLs
* 📊 **Link Management** – View and manage previously created links
* ⏳ **Custom Expiry (Optional)** – Set expiration time for links
* 🎯 **Unique URL Generation** – Avoids duplication with unique IDs
* 📱 **Responsive Design** – Works seamlessly across devices

---

## 🛠️ Tech Stack

### Frontend

* HTML, CSS, JavaScript 
* Tailwind CSS *(for styling)*

### Backend

* Node.js
* Express.js

### Database

* MongoDB 

---

## 📂 Folder Structure

```
url-shortener/
│
├── client/                # Frontend code
│   ├── src/
│   ├── public/
│   └── package.json
│
├── server/                # Backend code
│   ├── controllers/
│   ├── routes/
│   ├── models/
│   ├── config/
│   └── server.js
│
├── .env                   # Environment variables
├── package.json
└── README.md
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the repository

```bash
git clone https://github.com/your-username/url-shortener.git
cd url-shortener
```

### 2️⃣ Install dependencies

```bash
# Install backend dependencies
cd server
npm install

# Install frontend dependencies
cd ../client
npm install
```

### 3️⃣ Setup Environment Variables

Create a `.env` file in the server folder and add:

```
PORT=5000
MONGO_URI=your_mongodb_connection
BASE_URL=http://localhost:5000
```

### 4️⃣ Run the application

```bash
# Start backend
cd server
npm start

# Start frontend
cd ../client
npm start
```

---

## 📸 Screenshots (Optional)

*Add screenshots of your UI here*

---

## 📌 API Endpoints

| Method | Endpoint | Description              |
| ------ | -------- | ------------------------ |
| POST   | /shorten | Create short URL         |
| GET    | /:code   | Redirect to original URL |
| GET    | /urls    | Get all URLs             |

---

## 🔐 Future Improvements

* 🔑 User Authentication (Login/Signup)
* 📊 Analytics (click tracking, location, device info)
* 🌐 Custom Alias for URLs
* 📅 Expiry + Auto Delete
* 🚀 Deployment (AWS / Vercel / Render)

---

## 🤝 Contributing

Contributions are welcome!
Feel free to fork the repo and submit a pull request.

---

## 📄 License

This project is licensed under the MIT License.



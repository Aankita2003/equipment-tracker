# Equipment Tracker Application

A simple full-stack web application to manage and track equipment details.  
This project allows users to add, view, edit, and delete equipment records through a clean and user-friendly interface.

---

## 👩‍💻 Author

**Ankita Singh**

---

## 🛠️ Tech Stack

### Frontend
- React (Create React App)
- HTML, CSS, JavaScript

### Backend
- Node.js
- Express.js

### Database
- JSON file (`equipment.json`)

---

## ✨ Features

- View equipment list in a table format
- Add new equipment details
- Edit existing equipment records
- Delete equipment records
- Status-based color indicators
- Dashboard-style UI
- REST API integration
- Basic form validation

## 📁 Project Structure
equipment-tracker
├── backend
│ ├── server.js
│ ├── equipment.json
│ └── package.json
│
├── frontend
│ ├── src
│ │ ├── App.js
│ │ ├── App.css
│ │ ├── index.js
│ │ └── components
│ │ ├── EquipmentForm.js
│ │ └── EquipmentTable.js
│ └── package.json
│
└── README.md
 ## ▶️ How to Run the Project Locally

### 1️⃣ Run Backend Server

Open *Command Prompt (CMD)*:

cd backend
npm install
node server.js
Backend will start at:

http://localhost:5000
### 2️⃣ Run Frontend Application

Open another CMD window:

cd frontend
npm install
npm start


Frontend will start at:

http://localhost:3000
### 🔗 API Endpoints
Method	Endpoint	Description
- GET	/api/equipment	Get all equipment
- POST	/api/equipment	Add new equipment
- PUT	/api/equipment/:id	Update equipment
- DELETE	/api/equipment/:id	Delete equipment
### 📌 Assumptions
- JSON file is used instead of a database for simplicity

- No authentication or authorization implemented

- Designed for single-user usage

### 🚀 Future Enhancements

- Search and filter functionality

- Sorting and pagination

- Database integration (MongoDB)

- Improved UI and responsiveness

- Authentication support

### 📄 Notes

This project was developed as part of an internship/assignment to demonstrate understanding of full-stack development concepts using React and Node.js.

📬 Contact

Ankita Singh
GitHub: https://github.com/Aankita2003


# 🌐 InfoHub — ByteXL Assignment

A **Full-Stack Web Application (SPA)** built using **React + Node.js + Express** that integrates three everyday utilities into one unified interface:
1. 🌤 Real-time **Weather Display**
2. 💱 **Currency Converter** (INR → USD/EUR)
3. 💬 **Motivational Quote Generator**

---

## 🎯 Objective

The goal of the **InfoHub** project is to demonstrate proficiency in:
- Full-stack web development  
- Frontend state management in React  
- API creation and integration  
- Clean UI/UX design using plain CSS  

---

## 🧰 Tech Stack

| Layer | Technology | Purpose |
|--------|-------------|----------|
| **Frontend** | React (Vite) | SPA UI |
| **Backend** | Node.js + Express | REST API |
| **Data Fetching** | Axios | API communication |
| **Styling** | Plain CSS | Responsive, minimal UI |
| **External APIs** | OpenWeatherMap, ExchangeRate API, Quotable.io | Real data |

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the repository
```bash
git clone https://github.com/<your-username>/InfoHub-Challenge.git
cd InfoHub-Challenge

2️⃣ Setup Backend
cd server
npm install


Create a .env file in the /server folder:

OPENWEATHER_API_KEY=your_openweather_api_key_here
PORT=3001


Run the backend:

npm run dev


✅ Server runs at: http://localhost:3001

3️⃣ Setup Frontend
cd ../client
npm install


Start the React app:

npm run dev


✅ App runs at: http://localhost:5173

🗂️ Project Structure
InfoHub-Challenge/
│
├── client/                   # React Frontend
│   ├── src/
│   │   ├── components/
│   │   │   ├── WeatherModule.jsx
│   │   │   ├── CurrencyConverter.jsx
│   │   │   └── QuoteGenerator.jsx
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│   ├── package.json
│   └── vite.config.js
│
└── server/                   # Node.js/Express Backend
    ├── server.js
    ├── .env
    ├── package.json
    └── node_modules/

🌦️ API Endpoints
Endpoint	Description	Example
GET /api/weather?city=London	Fetch weather for city	{ "temperature": 22, "condition": "clear sky" }
GET /api/currency?amount=100	Convert INR → USD/EUR	{ "usd": 1.20, "eur": 1.10 }
GET /api/quote	Random motivational quote	{ "quote": "Be yourself...", "author": "Oscar Wilde" }
💡 Features

✅ Three integrated utilities (Weather, Currency, Quotes)
✅ SPA design — no page reloads
✅ State-based rendering with loading/error handling
✅ Responsive layout
✅ No Tailwind — plain CSS styling
✅ Cache disabled to ensure fresh API data

🚀 Deployment (Optional)

You can deploy this app using:

Frontend: Vercel
 or Netlify

Backend: Render
 or Vercel Serverless Functions

Make sure:

Your frontend API calls use relative paths (/api/...)

Your backend server is deployed and accessible publicly

🧩 Commands Summary
Purpose	Command
Initialize backend	npm init -y
Install backend deps	npm install express cors axios dotenv
Run backend	npm run dev
Create React app	npm create vite@latest client -- --template react
Install frontend deps	npm install axios
Run frontend	npm run dev
Build frontend	npm run build
Realtime Chat App
A simple real-time chat application built using Node.js, Express, Socket.IO, MongoDB, and React.

Features:
1.Real-time messaging using Socket.IO

2.Backend API with Express

3.MongoDB for storing data

4.Simple React frontend

How to Run:
1. Clone the project
git clone <https://github.com/SuheraS/Realtime-chat>
cd realtime-chat
2. Install backend dependencies
npm install
3. Install frontend dependencies
cd frontend
npm install
cd ..
4. Create .env file in root folder
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/realtimechat
JWT_SECRET=supersecretjwtkey
5. Start the backend
npm run dev
6. Start the frontend
cd frontend
npm start
How to Test
Open the app in your browser.

Open another tab or device.

Send a message from one tab — it should appear instantly in the other.

Tech Stack
Backend: Node.js, Express, Socket.IO, MongoDB, Mongoose

Frontend: React, Socket.IO Client

Notes
Make sure MongoDB is running before starting the server.
Change the MONGO_URI in .env if using MongoDB Atlas.
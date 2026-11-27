# Smart Home Management System

This project is a full-stack web application designed to manage smart home devices. Users can sign in, organize devices into rooms, turn devices ON/OFF, view activity logs, track usage, and receive overuse alerts and notifications. It includes a React frontend and a Node.js/Express backend, with Firebase Authentication and Cloud Firestore for user authentication and data storage.

---

## Project Structure

```
Smart-Home-Management-System/
├── frontend/   → All client-side code (React UI)
├── backend/    → Express server and REST API routes (Firebase Admin SDK)
```

---

## Frontend

### Tech Stack
- React 18
- React Router
- Vite (for bundling and local development)
- Firebase Authentication
- Cloud Firestore

### Key Files and Folders
- `index.html` – Main HTML entry point
- `src/` – React components, pages, and styles
- `src/pages/` – Devices, Rooms, Logs, Usage Records, Alerts, Notifications, Maintenance, Users, Login, Signup
- `src/firebaseConfig.js` – Firebase initialization (Auth and Firestore)
- `src/AuthContext.jsx` and `src/PrivateRoute.jsx` – Login state and protected routes
- `public/` – Static assets like images
- `firebase.json` – Firebase emulator configuration
- `.gitignore` – To ignore node_modules and build files

---

## Backend

### Tech Stack
- Node.js
- Express.js
- Firebase Admin SDK (Cloud Firestore)
- CORS

### Key Files and Folders
- `server.js` – Main server file
- `routes/` – API route handlers (users, devices, rooms, usageRecords, logs, alerts, maintenance, notifications)
- `firebase/firebaseConfig.js` – Firebase Admin initialization (create this file locally, see below)
- `.gitignore` – Ensures secrets and large files are ignored

---

## Features

- User signup, login and logout with Firebase Authentication
- Room and device management with ON/OFF control
- Live activity log of device status changes
- Usage tracking calculated from device logs
- Automatic overuse alerts and notifications
- Maintenance record management

---

## How to Run Locally

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Then open `http://localhost:5173` in your browser.

Update `src/firebaseConfig.js` with your own Firebase project configuration.

---

### Backend

```bash
cd backend
npm install
node server.js
```

The server runs on `http://localhost:5000`.

Create `backend/firebase/firebaseConfig.js` using your Firebase service account key:

```js
const admin = require('firebase-admin');
const serviceAccount = require('./serviceAccountKey.json');

admin.initializeApp({ credential: admin.credential.cert(serviceAccount) });

module.exports = { db: admin.firestore() };
```

---

## Security Note

Do not upload `serviceAccountKey.json` or any `.env` files to GitHub. Use `.gitignore` to keep them private and secure.

---

## Credits

Developed as a team as part of a full-stack project for learning and portfolio showcasing.

---

## License

This project is open source and available under the MIT License.

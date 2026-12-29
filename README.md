# CampusPulse 🎓

**Discover campus events. Connect with communities. Make every campus moment count.**

CampusPulse is a campus event discovery and registration platform built to bring student communities together. It provides a centralized space where students can explore upcoming events, discover activities based on their interests, register for events, and share new opportunities with others.

## ✨ Features

- **Event Discovery** – Explore campus events through a centralized event listing.
- **Category-Based Browsing** – Discover workshops, fests, music, dance, gaming, technology, sports, competitions, and more.
- **Search & Sorting** – Find relevant events using keywords and organize listings by date.
- **Detailed Event Information** – View event descriptions, organizers, schedules, venues, and registration links.
- **Event Registration** – Register for activities and keep track of your registered events.
- **Event Creation** – Submit new campus events with relevant details, including title, organizer, category, date, time, and venue.
- **User Authentication** – Create accounts, log in, maintain sessions, and securely log out.
- **Responsive Interface** – Access the platform through a user-friendly interface designed for the campus experience.

## 🛠️ Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Backend | Node.js, Express.js |
| Authentication | bcryptjs, Session Cookies |
| Styling | Custom CSS |
| Typography | DM Sans, Manrope, Playfair Display |

## 📁 Project Structure

```text
campus-pulse/
│
├── public/
│   └── ...
│
├── index.html
├── style.css
├── script.js
├── server.js
│
├── ani1.jpg
├── ani2.jpg
├── bgmi.jpg
├── cf.webp
├── cg.webp
├── kd.jpg
├── td.webp
│
├── package.json
├── package-lock.json
├── .env.example
└── .gitignore
```

## 🚀 Getting Started

Follow these steps to run CampusPulse locally.

### Prerequisites

Make sure you have the following installed:

- [Node.js](https://nodejs.org/)
- npm (included with Node.js)
- Git

### 1. Clone the repository

```bash
git clone https://github.com/shayan-builds/campus-pulse.git
```

### 2. Navigate to the project directory

```bash
cd campus-pulse
```

### 3. Install dependencies

```bash
npm install
```

### 4. Configure environment variables

Create a `.env` file in the root directory:

```env
PORT=3000
```

### 5. Start the development server

```bash
npm run dev
```

Open the application at:

```text
http://localhost:3000
```

To run the server without watch mode:

```bash
npm start
```

## 🔌 Backend API

The Express backend exposes the following endpoints:

| Method | Endpoint | Description |
|---|---|---|
| GET | `/health` | Check server availability |
| POST | `/signup` | Register a new user |
| POST | `/login` | Authenticate an existing user |
| GET | `/me` | Retrieve the current user |
| POST | `/logout` | End the current session |
| GET | `/events` | Fetch available campus events |
| GET | `/my-registrations` | Retrieve user registrations |
| POST | `/events` | Create a new event |
| POST | `/events/:id/register` | Register for an event |
| DELETE | `/events/:id` | Delete an event |

## ⚙️ Application Workflow

1. Users create an account or sign in.
2. They explore the available campus events.
3. Events can be searched, filtered by category, and sorted by date.
4. Selecting an event displays its detailed information.
5. Users can register for events and view their registrations.
6. Users can also contribute by submitting new campus events.

## 💾 Data Storage

The current backend uses in-memory data structures for managing users, sessions, events, and registrations.

As a result, newly created accounts and event-related changes are not permanently persisted and may be lost when the server restarts.

Database integration is a potential direction for future development.

## 🔮 Future Improvements

- Integrate a persistent database for long-term data storage.
- Introduce dedicated student, organizer, and administrator roles.
- Implement event editing and management.
- Add registration capacity management and waitlists.
- Improve event discovery and personalized recommendations.
- Introduce deployment and production monitoring.

## 👨‍💻 Author

**Md Shayan Ibrahim**

GitHub: [@shayan-builds](https://github.com/shayan-builds)

---

<div align="center">

**CampusPulse**

*Discover. Connect. Participate.* 🎓

</div>

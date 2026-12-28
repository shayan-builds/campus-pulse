# CampusPulse

**Discover what's happening around campus. Find events, connect with communities, and make your next campus moment count.**

CampusPulse is a campus event discovery and registration platform designed to bring student communities together. It provides a central place to explore upcoming campus activities, discover events by interest, register for them, and share new events with others.

## Features

- **Event Discovery** — Browse campus events through a centralized listing.
- **Category Filters** — Explore events across workshops, fests, music, dance, gaming, technology, sports, competitions, and more.
- **Search & Sorting** — Find events using keywords and sort listings by date.
- **Event Details** — View event descriptions, organizers, dates, timings, venues, and registration links.
- **Event Registration** — Register for events and view your registered events in one place.
- **Event Creation** — Submit new events with details such as title, organizer, category, date, time, venue, and optional links or images.
- **User Authentication** — Create an account, log in, maintain a session, and log out.
- **Responsive Interface** — A visually styled interface designed around a campus discovery experience.

## Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Backend | Node.js, Express.js |
| Authentication | bcryptjs, session cookies |
| Styling | Custom CSS |
| Fonts | DM Sans, Manrope, Playfair Display |

## Project Structure

```text
campus-pulse/
├── public/
│   └── ...
├── ani1.jpg
├── ani2.jpg
├── bgmi.jpg
├── cf.webp
├── cg.webp
├── kd.jpg
├── td.webp
├── index.html
├── style.css
├── script.js
├── server.js
├── package.json
├── package-lock.json
├── .env.example
└── .gitignore
```

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) installed
- npm (included with Node.js)
- Git

### 1. Clone the repository

```bash
git clone https://github.com/shayan-builds/campus-pulse.git
```

### 2. Navigate to the project

```bash
cd campus-pulse
```

### 3. Install dependencies

```bash
npm install
```

### 4. Configure environment variables

Create a `.env` file in the project root:

```env
PORT=3000
```

### 5. Start the development server

```bash
npm run dev
```

The application will be available at:

```text
http://localhost:3000
```

To start the server without watch mode:

```bash
npm start
```

## Backend API

The Express backend provides the following endpoints:

| Method | Endpoint | Description |
|---|---|---|
| GET | `/health` | Check server status |
| POST | `/signup` | Create a user account |
| POST | `/login` | Authenticate a user |
| GET | `/me` | Retrieve the current user |
| POST | `/logout` | End the current session |
| GET | `/events` | Retrieve campus events |
| GET | `/my-registrations` | Retrieve the user's registrations |
| POST | `/events` | Create a new event |
| POST | `/events/:id/register` | Register for an event |
| DELETE | `/events/:id` | Delete an event |

## How It Works

1. Users create an account or log in.
2. They browse the campus event listing.
3. Events can be filtered by category, searched, and sorted.
4. Selecting an event opens its detailed information.
5. Users can register and view their registrations.
6. Users can also submit new events through the event creation form.

## Current Data Storage

The current backend uses in-memory data structures for users, sessions, events, and registrations. This means newly created accounts and event-related changes are not permanently stored and may be lost when the server restarts.

A persistent database can be introduced in a future iteration.

## Future Improvements

- Integrate a persistent database.
- Add event organizer and administrator roles.
- Introduce event editing and management.
- Add registration capacity and waitlists.
- Improve event recommendations and discovery.
- Add deployment and production monitoring.

## Author

**Md Shayan Ibrahim**

GitHub: [@shayan-builds](https://github.com/shayan-builds)

---

*CampusPulse — Discover. Connect. Participate.*

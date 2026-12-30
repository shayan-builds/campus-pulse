<div align="center">

# 🎓 CampusPulse

### Discover campus events. Connect with communities. Make every campus moment count.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)

[✨ Features](#-features) • [🚀 Quick Start](#-quick-start) • [🔌 API](#-backend-api) • [🔮 Roadmap](#-roadmap)

</div>

---

## 📖 About

**CampusPulse** is a campus event discovery and registration platform built to bring student communities together. It gives students one place to explore upcoming events, find activities that match their interests, register, and share new opportunities with others.

> 🎉 Workshops • Fests • Music • Dance • Gaming • Technology • Sports • Competitions, and more.

<!-- Add screenshots here once you have them:
## 📸 Preview
![Home page](screenshots/home.png)
-->

## ✨ Features

<table>
<tr>
<td width="50%" valign="top">

### 🔍 Discover
- Centralized event listing
- Category-based browsing
- Keyword search
- Sorting by date

</td>
<td width="50%" valign="top">

### 📅 Participate
- Detailed event info: description, organizer, schedule, venue and links
- Event registration
- Track your registered events

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 📝 Create
- Submit new campus events with title, organizer, category, date, time and venue

</td>
<td width="50%" valign="top">

### 🔐 Secure & Friendly
- Sign up, log in and log out
- Session-based authentication
- Responsive, campus-focused interface

</td>
</tr>
</table>

## 🧰 Tech Stack

| Layer | Technologies |
|:--|:--|
| 🎨 **Frontend** | HTML5, CSS3, JavaScript |
| ⚙️ **Backend** | Node.js, Express.js |
| 🔐 **Authentication** | bcryptjs, Session Cookies |
| 💅 **Styling** | Custom CSS |
| 🔤 **Typography** | DM Sans, Manrope, Playfair Display |

## 🔄 How It Works

```mermaid
flowchart LR
    A([👤 Sign up / Log in]) --> B[🔍 Explore events]
    B --> C[🗂️ Search, filter, sort]
    C --> D[📄 View details]
    D --> E([✅ Register])
    B --> F([➕ Submit an event])
```

## 🚀 Quick Start

### Prerequisites

- [Node.js](https://nodejs.org/) (includes npm)
- [Git](https://git-scm.com/)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/shayan-builds/campus-pulse.git

# 2. Enter the project directory
cd campus-pulse

# 3. Install dependencies
npm install
```

### Environment Variables

Create a `.env` file in the root directory:

```env
PORT=3000
```

### Run the App

```bash
npm run dev    # development, with watch mode
npm start      # without watch mode
```

Then open **http://localhost:3000** 🎉

## 🔌 Backend API

| Method | Endpoint | Description |
|:--|:--|:--|
| 🟢 `GET` | `/health` | Check server availability |
| 🟡 `POST` | `/signup` | Register a new user |
| 🟡 `POST` | `/login` | Authenticate an existing user |
| 🟢 `GET` | `/me` | Retrieve the current user |
| 🟡 `POST` | `/logout` | End the current session |
| 🟢 `GET` | `/events` | Fetch available campus events |
| 🟢 `GET` | `/my-registrations` | Retrieve user registrations |
| 🟡 `POST` | `/events` | Create a new event |
| 🟡 `POST` | `/events/:id/register` | Register for an event |
| 🔴 `DELETE` | `/events/:id` | Delete an event |

## 📁 Project Structure

```text
campus-pulse/
├── public/
│   └── ...
├── index.html
├── style.css
├── script.js
├── server.js
├── ani1.jpg
├── ani2.jpg
├── bgmi.jpg
├── cf.webp
├── cg.webp
├── kd.jpg
├── td.webp
├── package.json
├── package-lock.json
├── .env.example
└── .gitignore
```

## 💾 Data Storage

> [!NOTE]
> The backend currently keeps users, sessions, events and registrations **in memory**. New accounts and event changes may be lost when the server restarts. Database integration is a potential future direction.

## 🔮 Roadmap

- [ ] Persistent database for long-term storage
- [ ] Student, organizer and administrator roles
- [ ] Event editing and management
- [ ] Registration capacity limits and waitlists
- [ ] Better discovery and personalized recommendations
- [ ] Deployment and production monitoring

## 👨‍💻 Author

<div align="center">

**Md Shayan Ibrahim**

[![GitHub](https://img.shields.io/badge/GitHub-shayan--builds-181717?style=for-the-badge&logo=github)](https://github.com/shayan-builds)

---

**CampusPulse** · *Discover. Connect. Participate.* 🎓

⭐ If you like this project, consider giving it a star!

</div>

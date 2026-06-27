# 🍿 MovieMatch

![MovieMatch Screenshot](./screenshot.png)

MovieMatch is a fun, room-based movie discovery application that helps you and your friends decide what to watch. Simply join a shared session, set your movie preferences, and start swiping! When everyone in the room swipes right on the same movie, it's a **match**! 🎉

## ✨ Features

- **Room-based Sessions**: Create a private room or join an existing one using a short, shareable code.
- **Real-time Sync**: Experience instantaneous updates using WebSockets as friends join the room and swipe.
- **Tailored Preferences**: Customize the movie pool before swiping by selecting your favorite:
  - 🎭 Genres
  - 🌐 Languages
  - ⏳ Release eras
- **Smart Merging**: The application intelligently builds a unified movie collection by combining everyone's preferences.
- **Live Matching**: Swipe left or right on movies. As soon as all room members swipe right on a movie, you get a real-time match notification!
- **Endless Discovery**: Powered by the TMDB API, fetch and swipe through thousands of movies asynchronously without running out of options.
- **Quick Previews**: Easily access YouTube trailer search URLs directly from the app to preview movies on the fly.

## 🛠 Tech Stack

- **Backend**: Python, FastAPI, Motor (MongoDB Async Driver)
- **Frontend**: React (Create React App + CRACO)
- **Real-time Engine**: WebSockets (`/api/ws/{room_code}`)
- **Database**: MongoDB (Collections: `rooms`, `swipes`, `matches`)
- **API Integration**: [The Movie Database (TMDB)](https://www.themoviedb.org/)

## 📂 Project Structure

```text
.
├── backend/
│   ├── server.py         # FastAPI application entry point
│   └── requirements.txt  # Python dependencies
├── frontend/
│   ├── src/App.js        # Main React component
│   ├── package.json      # Node.js dependencies
│   └── public/           # Static assets
├── run_app.sh            # Quickstart script
└── README.md             # You are here!
```

## 🚀 Getting Started

### Prerequisites

Ensure you have the following installed:
- **Python** 3.10+
- **Node.js** 18+ and **npm** 9+
- **MongoDB** running locally on `localhost:27017`
- A **[TMDB API Key](https://www.themoviedb.org/settings/api)** (Free account required)

#### macOS (Homebrew) MongoDB Install:
```bash
brew tap mongodb/brew
brew install mongodb-community
brew services start mongodb-community
```

### Environment Setup

1. Create a `backend/.env` file with the following variables:
   ```env
   MONGO_URL=mongodb://localhost:27017
   DB_NAME=moviematch
   CORS_ORIGINS=http://localhost:3000
   TMDB_API_KEY=your_tmdb_v3_api_key_here
   ```

2. (Optional) Create a `frontend/.env` file:
   ```env
   REACT_APP_BACKEND_URL=http://localhost:8000
   ```

### 🏃 Running the Application

**Option 1: One-command Quickstart (Recommended)**
From the repository root, simply run:
```bash
./run_app.sh
```
This script will install all dependencies and start both the backend and frontend simultaneously.

**Option 2: Manual Start**

**Backend:**
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r backend/requirements.txt
pip install uvicorn fastapi motor python-dotenv websockets wsproto
python -m uvicorn backend.server:app --reload --host 0.0.0.0 --port 8000 --env-file backend/.env
```

**Frontend:**
```bash
cd frontend
npm install
REACT_APP_BACKEND_URL=http://localhost:8000 npm start
```

### Accessing the App
- **Frontend App**: `http://localhost:3000`
- **Backend API Docs (Swagger)**: `http://localhost:8000/docs`

## 🔌 API Highlights

Here are some of the core REST endpoints used by the app:
- `POST /api/rooms/create` - Initialize a new room
- `POST /api/rooms/join` - Join an existing room via code
- `POST /api/rooms/start` - Lock in preferences and start swiping
- `POST /api/rooms/preferences` - Submit user-specific filters
- `GET /api/rooms/{room_code}/movies` - Fetch the tailored movie list
- `POST /api/swipe` - Record a user's swipe (like/dislike)
- `GET /api/matches/{room_code}` - Retrieve successful group matches

## 🔧 Troubleshooting

<details>
<summary><b>uvicorn: command not found</b></summary>
Ensure you are using the venv executable directly:

```bash
.venv/bin/python -m uvicorn backend.server:app --reload --host 0.0.0.0 --port 8000 --env-file backend/.env
```
</details>

<details>
<summary><b>Create room fails with DB timeout</b></summary>
Double-check that your local MongoDB service is actively running:

```bash
brew services start mongodb-community
```
</details>

<details>
<summary><b>WebSocket not upgrading</b></summary>
Make sure you have the necessary WebSocket dependencies installed in your Python environment:

```bash
pip install websockets wsproto
```
</details>


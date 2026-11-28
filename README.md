# Social Website (React Client)

A social networking front end built with React and Vite. Users can sign up, share posts with images, interact through likes and comments, manage friends and chat. It talks to the REST API in [SocialMedia_Backend](https://github.com/Gm786h/SocialMedia_Backend).

## Features

- Sign up / sign in with JWT stored in the browser
- News feed, post details, and post creation with image upload
- Friend search, friend requests and friends list
- One-to-one chat
- Profile picture upload
- Responsive UI with React-Bootstrap

## Tech Stack

React 19 · Vite · React Router 7 · React-Bootstrap · Axios · Fuse.js (fuzzy search) · Font Awesome / React Icons

## Getting Started

**Prerequisites:** Node.js 18+ and a running instance of the [backend](https://github.com/Gm786h/SocialMedia_Backend).

```bash
git clone https://github.com/Gm786h/social-website.git
cd social-website
npm install
cp .env.example .env     # point VITE_BASE_URL at your backend
npm run dev
```

Open the URL printed by Vite (default <http://localhost:5173>).

## Configuration

| Variable | Description |
| --- | --- |
| `VITE_BASE_URL` | Backend origin without a trailing slash or `/api` suffix (the app appends `/api/...`), e.g. `http://localhost:3000` |

The committed `.env` points to a hosted backend; use `.env.example` as the template for local development.

## Scripts

| Script | Description |
| --- | --- |
| `npm run dev` | Start the dev server |
| `npm run build` | Production build to `dist/` |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |

## Routes

| Path | Page |
| --- | --- |
| `/` | News feed (or sign in/up when logged out) |
| `/post` | Create a post |
| `/post/:id` | Post details |
| `/friends` | Friends list |
| `/friend-request` | Incoming friend requests |
| `/search` | Find users |
| `/chat` | Messages |
| `/profile-upload` | Upload profile photo |

## Project Structure

```text
src/
├── components/   # Header, Footer, Post
├── pages/        # Newsfeed, CreatePost, chat, Friends, SignInUpForm, …
├── App.jsx       # Routes and auth state
└── main.jsx      # Entry point
```

## Known Issues

Some client calls (e.g. `/api/profile/me`, `/api/likes/:id/status`) do not match the routes currently exposed by the backend (`/api/users/me`, `/api/likes/check/:id`); align them when deploying against a fresh backend.

## Roadmap

- Real-time chat (Socket.IO)
- Route guards for logged-out users
- Loading and error states, tests

## License

No license file is included yet; add one before reusing or redistributing this project.

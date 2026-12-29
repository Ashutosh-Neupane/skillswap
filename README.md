# SkillSwap

The start of a peer-to-peer skill exchange platform: people teach what they know and learn from others. The web interface is designed and uses sample data. The backend has its data models and server set up, but its API routes are not written yet.

## What works today

**Frontend** (sample data, not connected to the backend)

- Browse skills with search and filters, and a skill detail page
- Learning cart, sessions, messages, dashboard and profile pages
- Login and signup forms
- Light and dark themes

**Backend**

- Express server connected to MongoDB
- Mongoose models for users, learning carts, sessions, messages, notifications, feedback and video calls
- Socket.IO connection with a `join_room` event

## Planned

- API for accounts, users, connections, sessions and feedback
- Real-time chat
- Video calls over WebRTC
- Connecting the frontend to the API

## Stack

- **Frontend:** Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4, shadcn/ui
- **Backend:** Node.js, Express 5, TypeScript, MongoDB with Mongoose 9, Socket.IO 4

## Run it locally

You need Node.js 24 (see `.nvmrc`). The backend also needs MongoDB.

```bash
git clone https://github.com/Ashutosh-Neupane/skillswap.git
cd skillswap
```

**Frontend**, on <http://localhost:3000>:

```bash
cd frontend
npm install
npm run dev
```

**Backend**, on <http://localhost:5000>:

```bash
cd backend
npm install
cp .env.example .env   # then fill in the values
npm run dev
```

| Backend variable | Purpose |
|---|---|
| `MONGO_URI` | MongoDB connection string |
| `PORT` | Server port, 5000 by default |

For production, `npm run build` compiles the backend to `dist/` and `npm start` runs it.

## Structure

```
backend/
├── server.ts       Express and Socket.IO setup
├── config/         Database connection
├── models/         Mongoose models
└── src/routes/     API routes (empty for now)
frontend/
├── app/            Pages
├── components/     Page sections and UI components
└── hooks/, lib/
```

## License

MIT License © Ashutosh Neupane

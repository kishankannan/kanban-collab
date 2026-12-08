# Kanban Collab

A visual task board for quick reviews and day-to-day work. Open the app, continue as a guest, and you get a sandbox workspace with a starter board — no account required.

## Features

- **Guest access.** “Try as Guest” creates a user, a sandbox workspace, and a demo board (`To Do`, `In Progress`, `Done`). The session lasts 7 days in an `HttpOnly` cookie.
- **Boards.** Each workspace lists its boards with column and card counts. Opening a board loads its columns and cards.
- **Columns and cards.** Add, rename, and delete columns. Create cards inline, then edit title, description, priority (`LOW`, `MEDIUM`, `HIGH`, `URGENT`), and due date.
- **Drag and drop.** Reorder cards within a column or move them between columns. Positions are stored as fractional order keys so a move updates a single row.
- **Activity.** Board actions (created, updated, moved, deleted) are written to an activity log you can open from the board.

Mutations go through server actions and only succeed when the signed-in user owns the board’s workspace. GitHub sign-in and “upgrade account” are visible in the UI and are not wired up yet.

## Stack

- [Next.js](https://nextjs.org) 16 (App Router) and React 19
- Tailwind CSS 4
- [Prisma](https://www.prisma.io) 5 with PostgreSQL
- [@hello-pangea/dnd](https://github.com/hello-pangea/dnd) for drag and drop

## Getting started

You need Node.js and a PostgreSQL database.

1. Install dependencies:

```bash
npm install
```

2. Create a `.env` file in the project root:

```bash
DATABASE_URL="postgresql://USER:PASSWORD@localhost:5432/kanban_collab"
```

3. Push the Prisma schema to the database:

```bash
npx prisma db push
```

4. Start the dev server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) and choose **Try as Guest**.

## Scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the Next.js dev server |
| `npm run build` | Generate the Prisma client and build for production |
| `npm start` | Run the production server |
| `npm run lint` | Run ESLint |
| `npm run db:generate` | Regenerate the Prisma client |

## Project layout

- `app/` — pages and the guest session route (`/api/auth/guest`)
- `components/kanban/` — board, columns, card modal, and activity drawer
- `actions/` — server actions for cards, columns, and activity
- `lib/auth/session.ts` — cookie session and guest provisioning
- `prisma/schema.prisma` — users, sessions, workspaces, boards, columns, cards, activity

Product scope and user stories live in [`SPEC.md`](./SPEC.md).

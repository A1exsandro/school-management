# School Management Dashboard

> Admin dashboard for a school management system, built with Next.js 14 (App Router), TypeScript, Tailwind CSS and Recharts.

![Next.js](https://img.shields.io/badge/Next.js-14-000000?logo=nextdotjs)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-3-06B6D4?logo=tailwindcss&logoColor=white)
![Recharts](https://img.shields.io/badge/Recharts-3-22B5BF)

![Admin dashboard](docs/images/admin-dashboard.png)

---

## Features

- **Admin dashboard** with summary cards (students, teachers, parents, staff), a student gender chart, weekly attendance, yearly finance, an event calendar and announcements.
- **Charts** with Recharts: radial bar, grouped bars and line chart.
- **Responsive layout** with a sidebar menu that shrinks to icons on smaller screens and a top navigation bar, built with Tailwind CSS.
- **Route groups** in the App Router: one shared dashboard layout for the admin, teacher, student and parent pages.

## Status

Work in progress. The admin page is implemented with static sample data (`src/lib/data.ts`). The teacher, student, parent and sign-in pages are placeholders, and there is no back end or authentication yet.

## Tech Stack

| Area | Technologies |
|---|---|
| Framework | Next.js 14 (App Router), React 18 |
| Language | TypeScript |
| Styling | Tailwind CSS |
| Charts and calendar | Recharts, react-calendar |

## Running Locally

Requirements: Node.js 18.17 or newer.

```bash
npm install
npm run dev        # http://localhost:3000/admin
npm run build
npm run lint
```

## Project Structure

```text
src/
├── app/
│   ├── (dashboard)/        # Shared layout with menu and navbar
│   │   ├── admin/          # Admin dashboard
│   │   ├── teacher/        # Placeholder
│   │   ├── student/        # Placeholder
│   │   └── parent/         # Placeholder
│   └── sign-in/            # Placeholder
├── components/             # Menu, Navbar, UserCard, charts, EventCalendar, Announcements
└── lib/data.ts             # Sample data
```

## Acknowledgements

Based on the Next.js school management dashboard tutorial by [Lama Dev](https://www.youtube.com/@LamaDev).

# 🏏 IPL Ticket Booking

A mini web application for browsing upcoming IPL matches and booking stadium tickets. Built with **React + Vite** on the front end and **Supabase** as the backend database.

## Features

- **Home** – landing page for the application
- **Matches** – list of upcoming IPL fixtures with teams, venue and date
- **Book Ticket** – form to enter name, number of tickets, stand (General / VIP) and venue (Wankhede Stadium / M. Chinnaswamy Stadium), with a live booking summary
- **Booking History** – fetches and displays all saved bookings in a table
- Client-side routing with React Router and a shared navigation bar
- Booking data stored in a Supabase (PostgreSQL) `bookings` table

## Tech Stack

| Layer      | Technology                          |
|------------|-------------------------------------|
| Front end  | React 19, React Router 7            |
| Build tool | Vite                                |
| Backend/DB | Supabase (`@supabase/supabase-js`)  |
| Linting    | ESLint                              |

## Project Structure

```
web_app_mini_Project/
├── public/                 # Static assets (favicon, icons)
├── src/
│   ├── components/
│   │   └── Navbar.jsx      # Navigation bar
│   ├── pages/
│   │   ├── Home.jsx
│   │   ├── Matches.jsx     # Match cards
│   │   ├── Booking.jsx     # Ticket booking form
│   │   └── BookingHistory.jsx
│   ├── App.jsx             # Routes
│   ├── App.css / index.css # Styles
│   ├── main.jsx            # Entry point
│   └── supabase.js         # Supabase client setup
├── index.html
├── package.json
└── vite.config.js
```

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) 18 or later
- npm
- A free [Supabase](https://supabase.com/) project

### Installation

```bash
git clone https://github.com/karthikcompute/web_app_mini_Project.git
cd web_app_mini_Project
npm install
```

### Database setup

Create a `bookings` table in your Supabase project (SQL editor):

```sql
create table bookings (
  id bigint generated always as identity primary key,
  name text not null,
  tickets integer not null,
  stand text not null,
  venue text not null,
  created_at timestamptz default now()
);
```

Enable Row Level Security and add policies allowing `insert` and `select` for the `anon` role so the app can read and write bookings.

### Configure Supabase

Open `src/supabase.js` and set your own project URL and publishable (anon) key. For better practice, move them to a `.env` file:

```
VITE_SUPABASE_URL=your-project-url
VITE_SUPABASE_KEY=your-publishable-key
```

and read them with `import.meta.env.VITE_SUPABASE_URL` / `import.meta.env.VITE_SUPABASE_KEY`.

### Run the app

```bash
npm run dev
```

Then open the local URL shown in the terminal (usually http://localhost:5173).

### Other scripts

| Command           | Description                      |
|-------------------|----------------------------------|
| `npm run build`   | Create a production build        |
| `npm run preview` | Preview the production build     |
| `npm run lint`    | Run ESLint                       |

## Routes

| Path        | Page             |
|-------------|------------------|
| `/`         | Home             |
| `/matches`  | Upcoming matches |
| `/booking`  | Book a ticket    |
| `/history`  | Booking history  |

## Possible Improvements

- User authentication so people see only their own bookings
- Wire the "Book Ticket" button on each match card to pre-fill the booking form
- Fetch matches from the database instead of hard-coding them
- Seat selection and price calculation
- Form validation and better error messages

## Author

**Karthik** – B.Tech (AI & ML), REVA University, Bengaluru
GitHub: [@karthikcompute](https://github.com/karthikcompute)

# AgroSokoPriceMesh

A lightweight, serverless farm-gate produce price board built with **HTML5**, **JavaScript (ES6)**, and **Supabase (PostgreSQL)**. Market scouts and traders can post real-time crop prices by market town and unit measure, with instant cloud persistence.

## Tech Stack

- **Frontend:** HTML5, Vanilla JavaScript (ES6+)
- **Backend / Database:** Supabase Cloud PostgreSQL (`@supabase/supabase-js` v2)
- **Hosting:** GitHub Pages

## Features

- Real-time farm-gate price reporting (Crop, Market Town, Unit, Price in KES,Scout Name)
- Live cloud database synchronization with zero backend server setup
- Instant feed ordering from newest to oldest submissions

## Setup Instructions

1. Create a free project on [Supabase](https://supabase.com) and run `supabase_setup.sql` in the SQL Editor.
2. Add your Supabase **Project URL** and **Publishable / Anon Key** inside `index.html`.
3. Open `index.html` using VS Code Live Server or deploy directly via GitHub Pages.
